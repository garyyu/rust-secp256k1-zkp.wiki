As discussed in [[Range Proof|Range-Proof]], because of pedersen commitment's good obscuring feature, it's easy to create a fraud transaction like `3 = (-100) + 103`. So normally each output commitment must have a range proof published together with it.

The drawback of this technology is the range proof size is quite big, even with bullet proof, each proof need 675 bytes (read this [[Rang Proof Demo|Range-Proof#a-simple-demo-about-creating-a-range-proof]] for detail). A typical transaction size with 1 input and 2 outputs is ~1.6k bytes. Compare to Bitcoin, a typical bitcoin transaction ([example here](https://blockchain.info/tx/7e46a5ea9d9c19cd4d0c3d0a287419d7c1ae13049ac7ab8860b6ee0cec4ead17)) with 1 input and 2 outputs has the size of 225 bytes long. So, this will be the bottleneck of the transaction throughput for the chains which use pedersen commitment scheme.

Then, the question is, Is there any possibility to use pedersen commitment without range proof?

Let's take a look again into the practical balanced form of pedersen commitment, with excess and offset, 1 input and 2 outputs, plus 1 fee:
```
(ri*G + vi*H) + (excess'+ offset*G) = (roc*G + voc*H) + (ror*G + vor*H) + (0+fee*H)
```
Read [[this|Pedersen-Formulas-Summary]] about the detail of this formula.

To dismiss the output commitment range proof, we give 1st modification on above equation like this:
```
(ri*G+vi*H) + (excess'+offset*G) = (roc*G+0*H) + (ror*G+0*H) + (voc+vor+fee)*H
```
where
* `(voc+vor+fee)*H` means all output values without range proof must be transparently included into the transaction kernel, just like `fee`, both `voc` and `vor` are encoded as transparent parameter, and signed with `excess'`.
* `roc*G+0*H` is the _change output_ commitment.
* `ror*G+0*H` is the _receiver output_ commitment.

But wait! the commitment with the form `r*G+0*H` still need a range proof, to prove the value is not a negative number. Or, we have to prove both _change output_ and _receiver output_ are public key on EC `G`. Let's choose the latter one.

So, we give the 2nd modification:
* Signature with `excess' + roc*G + ror*G` as the public key, instead of `excess'` only.
then, 


But wait! again. As we know, there's a relation for the values:
* `vi = voc+vor+fee`

If we reveal both `voc` and `vor`, the _input commitment_ obscured value `vi` is forcedly revealed! that will be a disaster on the whole system. So, we give the following limitation:
* 1st limitation: if `vi` is included in _input commitment_ `ri*G + vi*H1`, `voc` must be included into _change output_ `roc*G + voc*H`

### Summary
To summarize the above analysis, we conclude 2 types of _pedersen commitment w/t range proof_:
1. `(ri*G+vi*H) + (excess'+offset*G) = (roc*G+voc*H) + (ror*G+0*H) + (vor+fee)*H`
2. `(ri*G+0*H) + excess'+ (offset*G+(vi-vor-voc-fee)*H) = (roc*G+0*H) + (ror*G+0*H)`

The 1st type commitment is useful for an use case that the sender want to generate a **_public output_** for example as a donation, but still have confidential protection on the _input commitment_ and the _change output_.

The 2nd type commitment will gain a lot (~8 times) on the chain throughput, with a loss on the transaction confidentiality, but still feasible to transaction cut-through (merging transactions across blocks, one of the excellent features of Mimblewimble protocol, for a compressed blockchain history).

We can name the 2nd type commitment as **_public transaction_**, in contrast with **_confidential transaction_**. The _public transaction_ is more popular for small high-frequency daily transaction. Thanks for dismissing the range proof, when we gain the higher throughput capacity, we could have another attractive gain: a much lower transaction fee for _public transaction_ than _confidential transaction_, up to ~1/8.

### Simulation

For the convenient writing, Let's define 2 types of _commitment_:
1. normal one: `r*G + v*H`, this _commitment_ will be encoded as 33 bytes (refer to [[Pedersen Commitment Demos|Pedersen-Commitment#more-interesting-demos]] for detail)
2. special one: `r*G || v`, this one will be encoded as 33 bytes + 8 bytes, bind 8 bytes transparent _value_ with 33 bytes commitment.

#### 1. Simulation of _Public Output_

Design:
* Let `xS` and `xR` are private keys of sender and receiver, which are used for _Schnorr Signature_.
* `xG = xSG+xRG` is used as the final signature's public key, this is a typical [[shared signature|Schnorr-Signatures-(Aggregate-Signatures)#key-aggregation]].
* `xS` comes from calculation: `xS = roc - ri - offset`.
* `xR` is the blinding factor of **_receiver output_**.
* The receiver need check the **_Pedersen Commitment_** balance, by `change_output + receiver_output + (-offset*G + (vor+fee)*H) = input + public_excess`, where `public_excess = xRG + xSG`.
* `kR` and `kS` are secret nonces of receiver and sender. `nonce_sum = kRG + kSG` is used for aggregated _Schnorr Signature_.
* The sign message is `fee || lock_height`.
* Instead of put `public_excess` (i.e. `xG`) as the _public key_ of the signature in _transaction kernel_, we publish both `xSG` and `xRG` into the _transaction kernel_. `xRG` is just another copy of **_receiver output_** commitment.
* When validating this transaction, miner need one more step to verify: `xRG` in _transaction kernel_ must equal to **_receiver output_** commitment.

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
    #[test]
    #[allow(non_snake_case)]
    fn simulate_public_output() {

        fn commit(value: u64, blinding: SecretKey) -> Commitment {
            let secp = Secp256k1::with_caps(ContextFlag::Commit);
            secp.commit(value, blinding).unwrap()
        }

        println!("\nCT Mutual Procedure: Round 1 (on sender side)");

        let sender_sk; // private key of sender
        let sender_kS; // secretnonce of sender

        let (input,change_output,fee,amount,lock_height,kSG,xSG,oS) = {

            let secp = Secp256k1::with_caps(ContextFlag::Full);

            let in_amount:  u64 = 10 * 1_000_000_000;
            let out_amount: u64 =  8 * 1_000_000_000;

            //--- step 2. Set lock_height for transaction kernel (current chain height)
            let lock_height: u64 = 10_000;   // just for example

            //--- step 3. Select inputs using desired selection strategy
            //simulate an UTXO as the input
            let blinding_input = SecretKey::new(&secp, &mut OsRng::new().unwrap());
            let input = commit(in_amount, blinding_input);

            //--- step 7. Skipped.
            //--- step 8. Calculate fee: tx_weight * 1_000_000 nG
            let fee: u64 = 8 * 1_000_000;

            //--- step 4. Create change_output
            //--- step 5. Select blinding factor for change_output
            let blinding_change_output = SecretKey::new(&secp, &mut OsRng::new().unwrap());
            let change_output = commit(in_amount-out_amount-fee, blinding_change_output);

            //--- step 9. Calculate total blinding excess sum xS1 (private scalar), for all inputs(-) and outputs(+)
            let xS1 = secp.blind_sum(vec![blinding_change_output], vec![blinding_input]).unwrap();

            //--- step 10. Select a random nonce kS (private scalar)
            let kS = SecretKey::new(&secp, &mut OsRng::new().unwrap());

            //--- step 11. Subtract random value oS (kernel offset) from xS1. Calculate xS = xS1 - oS
            let oS = SecretKey::new(&secp, &mut OsRng::new().unwrap());
            let xS = secp.blind_sum(vec![xS1], vec![oS]).unwrap();

            sender_sk = xS; // save for final round
            sender_kS = kS; // save for final round

            //--- step 12. Multiply xS and kS by generator G to create public curve points xSG and kSG
            let xSG = PublicKey::from_secret_key(&secp, &xS).unwrap();
            let kSG = PublicKey::from_secret_key(&secp, &kS).unwrap();

            //--- step 13. Add values to Slate for passing to other participants: UUID, inputs, change_outputs, fee, amount, lock_height, kSG, xSG, oS
            (input,change_output,fee,out_amount,lock_height,kSG,xSG,oS)
        };

        println!("\nCT Mutual Procedure: Round 1 Done. Sender post to Receiver: inputs, change_outputs, fee, amount, lock_height, kSG, xSG, oS");

        println!("\nCT Mutual Procedure: Round 2 (on receiver side)");

        let (sR, xRG, kRG, receiver_output) = {
            let secp = Secp256k1::with_caps(ContextFlag::Full);

            //--- step 1. Check fee against number of inputs, change_outputs +1 * receiver_output)
            //skipped.

            //--- step 2. Create receiver_output
            //--- step 3. Choose random blinding factor for receiver_output xR (private scalar)
            let xR = SecretKey::new(&secp, &mut OsRng::new().unwrap());
            let output = commit(0, xR);

            //--- step 4. Calculate message M = fee | lock_height
            let msg = Message::from_slice(&kernel_sig_msg(fee, lock_height)).unwrap();

            //--- step 5. Choose random nonce kR (private scalar)
            let kR = SecretKey::new(&secp, &mut OsRng::new().unwrap());

            //--- step 6. Multiply xR and kR by generator G to create public curve points xRG and kRG
            let xRG = PublicKey::from_secret_key(&secp, &xR).unwrap();
            let kRG = PublicKey::from_secret_key(&secp, &kR).unwrap();

            let xG = PublicKey::from_combination(&secp, vec![&xRG, &xSG]).unwrap();
            let excess_commit = Commitment::from_pubkey(&secp, &xG).unwrap();
            if true==secp.verify_commit_sum(
                vec![output, change_output,
                     commit(amount+fee, secp.blind_sum(vec![], vec![oS]).unwrap())],
                vec![input, excess_commit],
            ){
                println!("\ntotal sum balance OK:\toutput + change_output + (-offset*G + (amount+fee)*H) = input + excess");
            }else{
                println!("\ntotal sum balance NOK:\toutput + change_output + (-offset*G + (amount+fee)*H) != input + excess");
            }

            //--- step 7. Compute Schnorr challenge e = SHA256(M | kRG + kSG)
            //--- step 8. Compute Recipient Schnorr signature sR = kR + e * xR
            let nonce_sum = PublicKey::from_combination(&secp, vec![&kRG, &kSG]).unwrap();
            let sR = sign_single(&secp, &msg, &xR, Some(&kR), Some(&nonce_sum), Some(&nonce_sum)).unwrap();

            //--- step 9. Add sR, xRG, kRG to Slate
            //--- step 10. Create wallet output function rF that stores receiver_output in wallet
            //             with status "Unconfirmed" and identifying transaction log entry TR linking
            //             receiver_output with transaction.

            (sR, xRG, kRG, output)
        };

        println!("\nCT Mutual Procedure: Round 2 Done. Receiver post to Sender: sR, xRG, kRG, receiver_output");

        println!("\nCT Mutual Procedure: Final Round (on sender side)");

        let (s, _excess_commit, fee, lock_height, oS) = {
            let secp = Secp256k1::with_caps(ContextFlag::Full);

            //--- step 1. Calculate message M = fee | lock_height
            let msg = Message::from_slice(&kernel_sig_msg(fee, lock_height)).unwrap();

            //--- step 2. Compute Schnorr challenge e = SHA256(M | kRG + kSG)
            //--- step 3. Verify sR by verifying kRG = sRG - e * xRG
            let nonce_sum = PublicKey::from_combination(&secp, vec![&kRG, &kSG]).unwrap();
            let result = verify_single(&secp, &sR, &msg, Some(&nonce_sum), &xRG, true);
            if true==result {
                println!("Signature 'sR' Verification:\tOK");
            }else{
                println!("Signature 'sR' Verification:\tNOK");
            }

            //--- step 4. Compute Sender Schnorr signature sS = kS + e * xS
            let xS = sender_sk; // load sender's private key , which is saved in 1st round
            let kS = sender_kS; // load sender's secret nonce, which is saved in 1st round
            let sS = sign_single(&secp, &msg, &xS, Some(&kS), Some(&nonce_sum), Some(&nonce_sum)).unwrap();

            //--- step 5. Calculate final signature s = (sS+sR, kSG+kRG)
            let sig_vec = vec![&sR, &sS];
            let s = add_signatures_single(&secp, sig_vec, &nonce_sum).unwrap();

            //--- step 6. Calculate public key for s: xG = xRG + xSG
            let xG = PublicKey::from_combination(&secp, vec![&xRG, &xSG]).unwrap();
            let excess_commit = Commitment::from_pubkey(&secp, &xG).unwrap();
            if true==secp.verify_commit_sum(
                vec![receiver_output, change_output,
                     commit(amount+fee, secp.blind_sum(vec![], vec![oS]).unwrap())],
                vec![input, excess_commit],
            ){
                println!("\ntotal sum balance OK:\toutput + change_output + (-offset*G + (amount+fee)*H) = input + excess");
            }else{
                println!("\ntotal sum balance NOK:\toutput + change_output + (-offset*G + (amount+fee)*H) != input + excess");
            }

            //--- step 7. Verify s against excess values in final transaction using xG
            let result = verify_single(&secp, &s, &msg, Some(&nonce_sum), &xG, false);
            if true==result {
                println!("Signature 's' Verification:\tOK");
            }else{
                println!("Signature 's' Verification:\tNOK");
            }

            //--- step 8. Create Transaction Kernel Containing:
            //            Signature: s, Public key: xG, fee, lock_height, excess value: oS
            (s, excess_commit, fee, lock_height, oS)
        };

        println!("\nCT Mutual Procedure: Final Round Done. Sender post to mempool: s, 'public excess', fee, lock_height, oS, and input,outputs");

        let secp = Secp256k1::with_caps(ContextFlag::Commit);
        println!("\ns:\t\t{:?}\nxSG 2 commit:\t{:?}\nxRG 2 commit:\t{:?}\nfee:\t\t{:?}\nlock_height:\t{:?}\noS:\t\t{:?}\n",
                 s,
                 Commitment::from_pubkey(&secp, &xSG).unwrap(),
                 Commitment::from_pubkey(&secp, &xRG).unwrap(),
                 fee, lock_height, oS);

        println!("\nReceiver Output Commit:\t{:?}\nValue:\t{:?}", receiver_output, amount);
    }
```
</p></details>


And here is the running result:

```
$ cargo test --release simulate_public_output -- --nocapture

running 1 test

CT Mutual Procedure: Round 1 (on sender side)

CT Mutual Procedure: Round 1 Done. Sender post to Receiver: inputs, change_outputs, fee, amount, lock_height, kSG, xSG, oS

CT Mutual Procedure: Round 2 (on receiver side)

total sum balance OK:	output + change_output + (-offset*G + fee*H) = input + excess

CT Mutual Procedure: Round 2 Done. Receiver post to Sender: sR, xRG, kRG, receiver_output

CT Mutual Procedure: Final Round (on sender side)
Signature 'sR' Verification:	OK

total sum balance OK:	output + change_output + (-offset*G + (amount+fee)*H) = input + excess
Signature 's' Verification:	OK

CT Mutual Procedure: Final Round Done. Sender post to mempool: s, 'public excess', fee, lock_height, oS, and input,outputs

s:		Signature(b6d56564403bcd76289d9a2f59d56704b2e47fd01ce4cd2d00917cbddb2e63bcdda4ba49867cf6d5e707c34b52679675e1fc47bfd3f7f6e03a58f62ea14c1cbe)
xSG 2 commit:	Commitment(085f3b5ec0e27ca324c45bbb809f48dddbcca8c8ee7b00e4159f2d3b94ca724ec3)
xRG 2 commit:	Commitment(0895bc73cd32bde1609bb54260266d16cc3abcd2f2b832fd6d63e066fc22ed0aed)
fee:		8000000
lock_height:	10000
oS:		SecretKey(70a61bd021ed04c818ebb0fb09c153631344fe93b1a6f1feb1ba8ace1a5c62fe)


Receiver Output Commit:	Commitment(0895bc73cd32bde1609bb54260266d16cc3abcd2f2b832fd6d63e066fc22ed0aed)
Value:	8000000000
```

From this simulation, we see another drawback: _public output_ commitment must have a duplicate copy in _transaction kernel_, because there will be no mapping relationship between _output_ and _transaction kernel_ once a transaction is included into a block. Reasons for this duplication:

* If only put `xSG` into the _kernel_, we can't do signature verification without `xRG` (although `xRG` / _receiver output_ is there in a block, we can't find it; or after cut-through, _receiver output_ could have been removed)
* If just put `xG` (i.e. _public excess_) into the _kernel_, the commitment balance checking will not require _receiver output_ to attend, we can't guarantee the _receiver output_ commitment has `v=0` in its form `r*G+v*H`.

In case of multiple public _receiver output_, each _public output_ has a duplicate commitment embedded into _transaction kernel_.

#### 2. Simulation of _Public Transaction_

Design:
* Let `xS` and `xR` are private keys of sender and receiver, which are used for _Schnorr Signature_.
* `xG = xSG+xRG` is used as the final signature's public key, this is a typical [[shared signature|Schnorr-Signatures-(Aggregate-Signatures)#key-aggregation]].
* `xS` comes from calculation: `xS = roc - ri - offset`.
* `xR` is the blinding factor of **_receiver output_**.
* The receiver need check the **_Pedersen Commitment_** balance, by `change_output + receiver_output = input + public_excess + (offset*G + (vi-vor-voc-fee)*H)`, where `public_excess = xRG + xSG`.
* `kR` and `kS` are secret nonces of receiver and sender. `nonce_sum = kRG + kSG` is used for aggregated _Schnorr Signature_.
* The sign message is `fee || lock_height`.
* Instead of put `public_excess` (i.e. `xG`) as the _public key_ of the signature in _transaction kernel_, we publish 3: `roc*G`, `xSG1` and `xRG` into the _transaction kernel_, where `xSG1 = (-ri-offset)*G`. `xRG` is just another copy of **_receiver output_** commitment, `roc*G` is just another copy of _change output_ commitment.
* When validating this transaction, miner need 2 more stesp to verify:
  * `xRG` in _transaction kernel_ must equal to **_receiver output_** commitment.
  * `roc*G` in _transaction kernel_ must equal to **_change output_** commitment.

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
    #[test]
    #[allow(non_snake_case)]
    fn simulate_public_transaction() {

        fn commit(value: u64, blinding: SecretKey) -> Commitment {
            let secp = Secp256k1::with_caps(ContextFlag::Commit);
            secp.commit(value, blinding).unwrap()
        }

        println!("\nPT Mutual Procedure: Round 1 (on sender side)");

        let sender_sk; // private key of sender
        let sender_kS; // secretnonce of sender
        let sender_xSG1;

        let (input,change_output,fee,in_amount, out_amount,change_amount, lock_height,kSG,xSG,oS) = {

            let secp = Secp256k1::with_caps(ContextFlag::Full);

            let in_amount:  u64 = 10 * 1_000_000_000;
            let out_amount: u64 =  8 * 1_000_000_000;

            //--- step 2. Set lock_height for transaction kernel (current chain height)
            let lock_height: u64 = 10_000;   // just for example

            //--- step 3. Select inputs using desired selection strategy
            //simulate an UTXO as the input
            let blinding_input = SecretKey::new(&secp, &mut OsRng::new().unwrap());
            let input = commit(0, blinding_input);

            //--- step 7. Skipped.
            //--- step 8. Calculate fee: tx_weight * 1_000_000 nG
            let fee: u64 = 8 * 1_000_000;

            //--- step 4. Create change_output
            //--- step 5. Select blinding factor for change_output
            let blinding_change_output = SecretKey::new(&secp, &mut OsRng::new().unwrap());
            let change_output = commit(0, blinding_change_output);

            //--- step 9. Calculate total blinding excess sum xS1 (private scalar), for all inputs(-) and outputs(+)
            let xS1 = secp.blind_sum(vec![blinding_change_output], vec![blinding_input]).unwrap();

            //--- step 10. Select a random nonce kS (private scalar)
            let kS = SecretKey::new(&secp, &mut OsRng::new().unwrap());

            //--- step 11. Subtract random value oS (kernel offset) from xS1. Calculate xS = xS1 - oS
            let oS = SecretKey::new(&secp, &mut OsRng::new().unwrap());
            let xS = secp.blind_sum(vec![xS1], vec![oS]).unwrap();

            sender_sk = xS; // save for final round
            sender_kS = kS; // save for final round

            //--- step 12. Multiply xS and kS by generator G to create public curve points xSG and kSG
            let xSG = PublicKey::from_secret_key(&secp, &xS).unwrap();
            let kSG = PublicKey::from_secret_key(&secp, &kS).unwrap();

            let xSG1 = PublicKey::from_secret_key(&secp, &secp.blind_sum(vec![], vec![blinding_input,oS]).unwrap()).unwrap();
            sender_xSG1 = xSG1;

            //--- step 13. Add values to Slate for passing to other participants: UUID, inputs, change_outputs, fee, amount, lock_height, kSG, xSG, oS
            (input,change_output,fee,in_amount,out_amount,in_amount-out_amount-fee,lock_height,kSG,xSG,oS)
        };

        println!("\nPT Mutual Procedure: Round 1 Done. Sender post to Receiver: inputs, change_outputs, fee, amount, lock_height, kSG, xSG, oS");

        println!("\nPT Mutual Procedure: Round 2 (on receiver side)");

        let (sR, xRG, kRG, receiver_output) = {
            let secp = Secp256k1::with_caps(ContextFlag::Full);

            //--- step 1. Check fee against number of inputs, change_outputs +1 * receiver_output)
            //skipped.

            //--- step 2. Create receiver_output
            //--- step 3. Choose random blinding factor for receiver_output xR (private scalar)
            let xR = SecretKey::new(&secp, &mut OsRng::new().unwrap());
            let output = commit(0, xR);

            //--- step 4. Calculate message M = fee | lock_height
            let msg = Message::from_slice(&kernel_sig_msg(fee, lock_height)).unwrap();

            //--- step 5. Choose random nonce kR (private scalar)
            let kR = SecretKey::new(&secp, &mut OsRng::new().unwrap());

            //--- step 6. Multiply xR and kR by generator G to create public curve points xRG and kRG
            let xRG = PublicKey::from_secret_key(&secp, &xR).unwrap();
            let kRG = PublicKey::from_secret_key(&secp, &kR).unwrap();

            let xG = PublicKey::from_combination(&secp, vec![&xRG, &xSG]).unwrap();
            let excess_commit = Commitment::from_pubkey(&secp, &xG).unwrap();
            if true==secp.verify_commit_sum(
                vec![output, change_output],
                vec![input, excess_commit,
                     commit(in_amount-out_amount-change_amount-fee, secp.blind_sum(vec![oS], vec![]).unwrap())],
            ){
                println!("\ntotal sum balance OK:\toutput + change_output = input + excess - (offset*G + (in_amount-out_amount-change_amount-fee)*H)");
            }else{
                println!("\ntotal sum balance NOK:\toutput + change_output != input + excess - (offset*G + (in_amount-out_amount-change_amount-fee)*H)");
            }

            //--- step 7. Compute Schnorr challenge e = SHA256(M | kRG + kSG)
            //--- step 8. Compute Recipient Schnorr signature sR = kR + e * xR
            let nonce_sum = PublicKey::from_combination(&secp, vec![&kRG, &kSG]).unwrap();
            let sR = sign_single(&secp, &msg, &xR, Some(&kR), Some(&nonce_sum), Some(&nonce_sum)).unwrap();

            //--- step 9. Add sR, xRG, kRG to Slate
            //--- step 10. Create wallet output function rF that stores receiver_output in wallet
            //             with status "Unconfirmed" and identifying transaction log entry TR linking
            //             receiver_output with transaction.

            (sR, xRG, kRG, output)
        };

        println!("\nPT Mutual Procedure: Round 2 Done. Receiver post to Sender: sR, xRG, kRG, receiver_output");

        println!("\nPT Mutual Procedure: Final Round (on sender side)");

        let (s, xSG1, fee, lock_height, oS) = {
            let secp = Secp256k1::with_caps(ContextFlag::Full);

            //--- step 1. Calculate message M = fee | lock_height
            let msg = Message::from_slice(&kernel_sig_msg(fee, lock_height)).unwrap();

            //--- step 2. Compute Schnorr challenge e = SHA256(M | kRG + kSG)
            //--- step 3. Verify sR by verifying kRG = sRG - e * xRG
            let nonce_sum = PublicKey::from_combination(&secp, vec![&kRG, &kSG]).unwrap();
            let result = verify_single(&secp, &sR, &msg, Some(&nonce_sum), &xRG, true);
            if true==result {
                println!("Signature 'sR' Verification:\tOK");
            }else{
                println!("Signature 'sR' Verification:\tNOK");
            }

            //--- step 4. Compute Sender Schnorr signature sS = kS + e * xS
            let xS = sender_sk; // load sender's private key , which is saved in 1st round
            let kS = sender_kS; // load sender's secret nonce, which is saved in 1st round
            let sS = sign_single(&secp, &msg, &xS, Some(&kS), Some(&nonce_sum), Some(&nonce_sum)).unwrap();

            //--- step 5. Calculate final signature s = (sS+sR, kSG+kRG)
            let sig_vec = vec![&sR, &sS];
            let s = add_signatures_single(&secp, sig_vec, &nonce_sum).unwrap();

            //--- step 6. Calculate public key for s: xG = xRG + xSG
            let xSG1 = sender_xSG1; // load
            let xG = PublicKey::from_combination(&secp,
                                                 vec![&xRG, &xSG1, &change_output.to_pubkey(&secp).unwrap()]).unwrap();
            let excess_commit = Commitment::from_pubkey(&secp, &xG).unwrap();
            if true==secp.verify_commit_sum(
                vec![receiver_output, change_output],
                vec![input, excess_commit,
                     commit(in_amount-out_amount-change_amount-fee, secp.blind_sum(vec![oS], vec![]).unwrap())],
            ){
                println!("\ntotal sum balance OK:\toutput + change_output = input + excess - (offset*G + (in_amount-out_amount-change_amount-fee)*H)");
            }else{
                println!("\ntotal sum balance NOK:\toutput + change_output != input + excess - (offset*G + (in_amount-out_amount-change_amount-fee)*H)");
            }

            //--- step 7. Verify s against excess values in final transaction using xG
            let result = verify_single(&secp, &s, &msg, Some(&nonce_sum), &xG, false);
            if true==result {
                println!("Signature 's' Verification:\tOK");
            }else{
                println!("Signature 's' Verification:\tNOK");
            }

            //--- step 8. Create Transaction Kernel Containing:
            //            Signature: s, Public key: xG, fee, lock_height, excess value: oS
            (s, xSG1, fee, lock_height, oS)
        };

        println!("\nPT Mutual Procedure: Final Round Done. Sender post to mempool: s, xSG1, fee, lock_height, oS, and input,outputs");

        let secp = Secp256k1::with_caps(ContextFlag::Commit);
        println!("\ns:\t\t{:?}\nxSG1 2 commit:\t{:?}\nchange commit:\t{:?}\nxRG 2 commit:\t{:?}\nfee:\t\t{:?}\nlock_height:\t{:?}\noS:\t\t{:?}\n",
                 s,
                 Commitment::from_pubkey(&secp, &xSG1).unwrap(),
                 change_output,
                 Commitment::from_pubkey(&secp, &xRG).unwrap(),
                 fee, lock_height, oS);

        println!("\nReceiver Output Commit:\t{:?}\nValue:\t{:?}", receiver_output, out_amount);
        println!("\nChange Output Commit:\t{:?}\nValue:\t{:?}", change_output, change_amount);
    }
```
</p></details>


And here is the running result:

```
$ cargo test --release simulate_public_transaction -- --nocapture

running 1 test

PT Mutual Procedure: Round 1 (on sender side)

PT Mutual Procedure: Round 1 Done. Sender post to Receiver: inputs, change_outputs, fee, amount, lock_height, kSG, xSG, oS

PT Mutual Procedure: Round 2 (on receiver side)

total sum balance OK:	output + change_output = input + excess - (offset*G + (in_amount-out_amount-change_amount-fee)*H)

PT Mutual Procedure: Round 2 Done. Receiver post to Sender: sR, xRG, kRG, receiver_output

PT Mutual Procedure: Final Round (on sender side)
Signature 'sR' Verification:	OK

total sum balance OK:	output + change_output = input + excess - (offset*G + (in_amount-out_amount-change_amount-fee)*H)
Signature 's' Verification:	OK

PT Mutual Procedure: Final Round Done. Sender post to mempool: s, xSG1, fee, lock_height, oS, and input,outputs

s:		Signature(9b5c4d1f2fcd53345289ae953b708af5654dbde4ac06493e221f6abf087ca45148d50b28b2967ab6c2266809d7a6fb5f36b18880553a657eda34d2c4b5f4cc3b)
xSG1 2 commit:	Commitment(09e4691039835d2e6572d8e9f5e5911262e6ab65323c9833cb805e3069deb415d3)
change commit:	Commitment(09eb8eadceeaa5e7b09775867a4e68b71cf6bbe383cd23975fbc3f03716290912a)
xRG 2 commit:	Commitment(0929a8cc0a1a5631b7a478fd5b55ef75076b6a281177323a8b851ed058c514a9b1)
fee:		8000000
lock_height:	10000
oS:		SecretKey(45553649e162758efc10a5a406b62a65a09f248e40179e8563dfadadca547763)


Receiver Output Commit:	Commitment(0929a8cc0a1a5631b7a478fd5b55ef75076b6a281177323a8b851ed058c514a9b1)
Value:	8000000000

Change Output Commit:	Commitment(09eb8eadceeaa5e7b09775867a4e68b71cf6bbe383cd23975fbc3f03716290912a)
Value:	1992000000
```
 
Let's look back above **_public transaction_**, this simulation is just like a pure game, and no practical value on it. Because in _public transaction_, the published _public output_ is just some address which is quite same as Bitcoin address! and all those `excess'`, `offset`, and _Shared Signature_ are not necessary at all. I will discuss details at next page.

