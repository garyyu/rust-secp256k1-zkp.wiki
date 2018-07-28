Range Proof is used to prove, with zero-knowledge (i.e. without revealing the amount or the blinding factor), that the value committed to in a given [[Pedersen Commitment|Pedersen-Commitment]] falls within a certain range in [0, 2^64], so that user cannot exploit the blinding to produce overflow attacks, etc.

**Why** _range proof_ is necessary for each _output_ commitment?

Let's have a simple example to demo it.

Suppose we have a transaction case that Alice spend 3 coins to send Bob 2 coins and get 1 coins change. In this transaction, we have:
* 1 _input_ commitment: `113*G+3*H`, the original _UTXO_ of Alice, used in this transaction as the _input_.
* 2 _output_ commitments: `42*G+1*H` (the change of Alice), and `99*G+2*H` (the _output_ for Bob).
* 1 _transaction kernel_, which include 3 parts:
  * msg (a random number in this example).
  * excess (`13*G`, i.e. `k1*G`, after splitting the key `k = k1 + k2`.
  * signature (with private key: `13`, i.e. `k1`.
* offset: `15`, i.e. `k2`. Note: `k=k1+k2=28`.

A detail data of this transaction could be like this: (read [[Transaction Aggregation|Transaction-Aggregation]] for the more info about this transaction example.)

```
  input=113*G+3*H:	Commitment(0955e54cd28baa1416c1f795f6ddba1c2d1f760c9d9b515360ef944babe3eea352)
output1= 99*G+2*H:	Commitment(0878992a66a47907eefad338908cd0a44941aa4219706a2c9d0de2fa0559863eaa)
output2= 42*G+1*H:	Commitment(091c1f29a819b7d3fde56f425692e9cb9a6682ae412a1a1019b3261da6439371e6)

	msg:		Message(d851581d434b9f2718b89f3441b13062e651cdbc4752e99767b706d640ede882)
	excess w/ k1*G:	Commitment(09f28773c2d975288bc7d1d205c3748651b075fbc6610e58cddeeddf8f19405aa8)
	Signature:	Signature(91bb7da507b3c8b67b0e47e35f1406b5b92381a8edba6b5f9755f79f0555d848bb0b333aa0f6dd67d5fb414620c2d3da74f5f9dce409726b4a89c9ad953ec10e)
	k2:		SecretKey(000000000000000000000000000000000000000000000000000000000000000f)

sum with k2*G verify OK:	output1 + output2 = input + excess + k2*G
```

Now, let's do a little change on it to create a fraud transaction:)

* 1 _input_ commitment: `113*G+3*H`, the original _UTXO_ of Alice, used in this transaction as the _input_.
* 2 _output_ commitments: `42*G-100*H` (the change of Alice), and `99*G+103*H` (the _output_ for Bob).
* 1 _transaction kernel_, which include 3 parts:
  * msg (a random number in this example).
  * excess (`13*G`, i.e. `k1*G`, after splitting the key `k = k1 + k2`.
  * signature (with private key: `13`, i.e. `k1`.
* offset: `15`, i.e. `k2`. Note: `k=k1+k2=28`.

A detail data of this transaction could be like this:

```
  input=113*G+3*H:	Commitment(0955e54cd28baa1416c1f795f6ddba1c2d1f760c9d9b515360ef944babe3eea352)
output1= 99*G+103*H:	Commitment(09c1e7b18f9017d841818216898314e81695a06a345cfcce718eb812f82041fbee)
output2= 42*G-100*H:	Commitment(0873522e199ee81d7dbd456209e094283528111f72a733166a65eb8550bfe7f62d)

	msg:		Message(c5191b7fd4053934648ba40cb3fe2025acfcb3f6e61da106833da70e7786c17c)
	excess w/ k1*G:	Commitment(0877823b75d8b7e01d6c0184ac8808513f18c2277b4870717d01d24277f8acdc8e)
	Signature:	Signature(0c582d2638d78292e5c718b093cbb5efdd49092b6d22d4a962d2942e2763dd7b0af1a0d99767fecf52b74dca3f40fb61eb3f52595c24a119388d0c81660b270d)
	k2:		SecretKey(000000000000000000000000000000000000000000000000000000000000000f)
Signature verify NOK

sum with k2*G verify OK:	output1 + output2 = input + excess + k2*G
```

You can run this demo to check the result:

Environment preparation:
```
$ git clone https://github.com/garyyu/rust-secp256k1-zkp.git
$ cd rust-secp256k1-zkp
$ cargo build --release
```

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
    #[test]
    fn test_demo_fraud_transactions() {
        let secp = Secp256k1::with_caps(ContextFlag::Commit);

        fn commit(value: u64, blinding: SecretKey) -> Commitment {
            let secp = Secp256k1::with_caps(ContextFlag::Commit);
            secp.commit(value, blinding).unwrap()
        }

        let mut r1 = SecretKey([0;32]);
        let mut r2 = SecretKey([0;32]);
        let mut r3 = SecretKey([0;32]);

        r1.0[31] = 113;     // input
        r3.0[31] = 42;      // for change
        r2.0[31] = 113-42;  // total blinding factor from sender

        // split original r=28 into k1+k2
        let mut k1 = SecretKey([0;32]);
        let mut k2 = SecretKey([0;32]);
        k1.0[31] = 13;
        k2.0[31] = 15;

        let input = commit(3, r1);
        let output1 = commit(103, secp.blind_sum(vec![r2, k1, k2], vec![]).unwrap());
        let output2 = commit(<u64>::max_value()-100+1, r3);
        let tmp = commit(103, secp.blind_sum(vec![r2, k1], vec![]).unwrap());

        // publish k1*G as excess and k2, instead of (k1+k2)*G
        let excess = secp.commit_sum(vec![tmp, output2], vec![input]).unwrap();

        println!("  input=113*G+3*H:\t{:?}\noutput1= 99*G+103*H:\t{:?}\noutput2= 42*G-100*H:\t{:?}",
                 input,
                 output1,
                 output2,
        );

        // sign it only with k1 instead of (k1+k2)

        let mut msg = [0u8; 32];
        thread_rng().fill_bytes(&mut msg);
        let msg = Message::from_slice(&msg).unwrap();

        let sig = secp.sign(&msg, &k1).unwrap();

        let pubkey = excess.to_pubkey(&secp).unwrap();

        println!("\n\tmsg:\t\t{:?}\n\texcess w/ k1*G:\t{:?}\n\tSignature:\t{:?}\n\tk2:\t\t{:?}",
                 msg,
                 excess,
                 sig,
                 k2,
        );

        // check that we can successfully verify the signature with the public key
        if let Ok(_) = secp.verify(&msg, &sig, &pubkey) {
            println!("Signature verify OK");
        } else {
            println!("Signature verify NOK");
        }

        if true==secp.verify_commit_sum(
            vec![output1, output2],
            vec![input, excess],
        ){
            println!("\n\"subset sum\" verify OK:\toutput1+output2 = input+excess");
        }else{
            println!("\n\"subset sum\" verify NOK:\toutput1+output2 != input+excess");
        }

        if true==secp.verify_commit_sum(
            vec![output1, output2],
            vec![input, excess, commit(0, k2)],
        ){
            println!("\nsum with k2*G verify OK:\toutput1 + output2 = input + excess + k2*G");
        }else{
            println!("\nsum with k2*G verify NOK:\toutput1 + output2 != input + excess + k2*G");
        }
    }
```

</p></details>


And here is the demo executing command:

```
$ cargo test test_demo_fraud_transactions -- --nocapture
```

**Explain**
* In source code `let output2 = commit(<u64>::max_value()-100+1, r3);`  We use `MAX-100+1` to simulate `-100`, this is because the library API don't allow to use negative value. Since it's true that **in pure bit view** for any positive integer `n`, we have:  `-n = MAX - n +1`.
* Several simple example for understanding above theorem:
  * for 2 bits integers:  `-1 = b11, 3-1+1 = b11`;  `-2 = b10, 3-2+1=b10`
  * for 4 bits integers:  `-5 = b1011, 15-5+1 = b1011`; `-3 = b1101, 15-3+1=b1101`; ...    
* In practical situation, this rust lib and secp256k1-zkp lib need to modify this API to support negative value. But since here is just a demo for a fraud transaction, we use the explained workaround for this API, that's enough to understand the problem which _Range Proof_ want to solve.
* So, look at above transaction, because of _pedersen commitment_'s good obscuring function, nobody can know this transaction is a fraud one: Alice only has _3_ coins but send Bob `103` coins! and get a negative value `-100` as the change _output_!




