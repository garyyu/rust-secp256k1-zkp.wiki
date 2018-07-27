## Definition

A _Pedersen Commitment_ can be expressed as:

    r*G + v*H

Where:

* _r_ is a private key used as a blinding factor, _G_ is an _**Elliptic Curve**_ (in the remaining part, we will use abbreviation _**EC**_ for it) and
  their product `r*G` is the public key for _r_ on _G_.
* _v_ is the value of an input or output and _H_ is another _EC_.

Neither _v_ nor _r_ can be deduced, leveraging the fundamental properties of _EC_ Cryptography. 

In the privacy transaction design, any value in a transaction will be expressed as a _Pedersen Commitment_, to obscure the values of the transaction, and then nobody can deduce the real values from the public chain database (i.e Blockchain). 

## EC Parameters

Let's take a look at what's the exact value of _G_ and _H_ in _Pedersen Commitment_ formula (in this _rust-secp256k1-zkp_ library context):
* _G_ definition: 
  * In _(X,Y)_ coordinates form as [reference code here](https://github.com/garyyu/rust-secp256k1-zkp/blob/master/src/constants.rs#L73-L87):
    * _X_: 79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798
    * _Y_: 483ada7726a3c4655da4fbfc0e1108a8fd17b448a68554199c47d08ffb10d4b8
  * In _compressed form_ as [reference code here](https://github.com/garyyu/rust-secp256k1-zkp/blob/master/src/constants.rs#L89-L96):
    * 0a 79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798
* _H_ definition:
  * In _compressed form_ as [reference code here](https://github.com/garyyu/rust-secp256k1-zkp/blob/master/src/constants.rs#L98-L105):
    * 11 50929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0

**Note**:

* If no special note, the showed hexadecimal serialization in this wiki always in [**Little Endian**](https://en.wikipedia.org/wiki/Endianness) format, i.e. [**Most Significant Byte**](https://en.wikipedia.org/wiki/Bit_numbering#Most_significant_byte) is showed on left (first). 
 
* An _EC_ defined as follows: 
  * {(x,y)∈ℝ^2 | y^2=x^3+ax+b, 4a^3+27b^2≠0} ∪ {0} 
  * We denote our [point at infinity](https://en.wikipedia.org/wiki/Point_at_infinity) with the symbol 0 (zero). So a point in _EC_ has (_X_,_Y_) coordinates, that's why we see _GENERATOR_X_ and _GENERATOR_Y_ in above links, which are X and Y coordinate of the generator _G_.

* According to [Bitcoin WiKi](https://en.bitcoin.it/wiki/Secp256k1), above _EC_ base point _G_ is same as Bitcoin.

* About **compressed form** of _EC_ point. The EC point (_X_, _Y_) serialization is _04_+_X_+_Y_ as uncompressed, and (_02_+_X_ as compressed if _Y_ is even), and (_03_+_X_ as compressed if _Y_ is odd). But, wait, why above links show the compressed form of _G_ and _H_ has _0x0a_ and _0x11_ as first byte? instead of _0x02_ or _0x03_.

TBC

## Run Code to Check

Let's check it by run a _Rust_ test:
```
$ git clone https://github.com/garyyu/rust-secp256k1-zkp.git
$ cd rust-secp256k1-zkp
$ cargo test test_show_g_and_h -- --nocapture
```
<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
	#[test]
	fn test_show_g_and_h() {

		println!("G in (X,Y) coordinates form:\n\tX={:02x?}\n\tY={:02x?}\n\nG in compressed form:\n\t{:02x?}\n\nH in compressed form:\n\t{:02x?}",
                 SecretKey(constants::GENERATOR_X),
                 SecretKey(constants::GENERATOR_Y),
				 Commitment(constants::GENERATOR_G),
                 Commitment(constants::GENERATOR_H),
		);
	}

```
</p></details>
Running result:

```
running 1 test
G in (X,Y) coordinates form:
	X=SecretKey(79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798)
	Y=SecretKey(483ada7726a3c4655da4fbfc0e1108a8fd17b448a68554199c47d08ffb10d4b8)

G in compressed form:
	Commitment(0a79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798)

H in compressed form:
	Commitment(1150929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0)
```

## More Interesting Demos
Now, let's do some more interesting demos.

### First Demo
What will _Pedersen Commitment_ `r*G + v*H` look like if _r=0_ and _v=1,2,3..._?
<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
	#[test]
	fn test_pedersen_zero_r() {

		fn commit(value: u64) -> Commitment {
			let secp = Secp256k1::with_caps(ContextFlag::Commit);
			let blinding = ZERO_KEY;
			secp.commit(value, blinding).unwrap()
		}

		println!("0*G+1*H:\t{:?}\n0*G+2*H:\t{:?}\n0*G+3*H:\t{:?}",
				 commit(1),
				 commit(2),
				 commit(3),
		);
	}
```

</p></details>
Running result:

```
$ cargo test test_pedersen_zero_r -- --nocapture

running 1 test
0*G+1*H:	Commitment(0950929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0)
0*G+2*H:	Commitment(08fad265e0a0178418d006e247204bcf42edb6b92188074c9134704c8686eed37a)
0*G+3*H:	Commitment(085ef47fcde840a435e831bbb711d466fc1ee160da3e15437c6c469a3a40daacaa)
```

And then, What will _Pedersen Commitment_ `r*G + v*H` look like if _v=0_ and _r=1,2,3..._?
<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
	#[test]
	fn test_pedersen_zero_v() {

		fn commit(blinding: SecretKey) -> Commitment {
			let secp = Secp256k1::with_caps(ContextFlag::Commit);
			secp.commit(0, blinding).unwrap()
		}

		let mut r1 = SecretKey([0;32]);
		let mut r2 = SecretKey([0;32]);
		let mut r3 = SecretKey([0;32]);

		r1.0[31] = 1;
		r2.0[31] = 2;
		r3.0[31] = 3;

		println!("1*G+0*H:\t{:?}\n2*G+0*H:\t{:?}\n3*G+0*H:\t{:?}",
				 commit(r1),
				 commit(r2),
				 commit(r3),
		);
	}
```

</p></details>
Running result:

```
$ cargo test test_pedersen_zero_v -- --nocapture

running 1 test
1*G+0*H:	Commitment(0879be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798)
2*G+0*H:	Commitment(08c6047f9441ed7d6d3045406e95c07cd85c778e4b8cef3ca7abac09b95c709ee5)
3*G+0*H:	Commitment(09f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9)
```

### Second Demo
If an _input_ commitment is `113*G + 3*H`, and it connects to two _output_ commitment: `71*G + 2*H` and `42*G + 1*H`, that means these 2 outputs _spent_ that 1 input, does the _input_ equal to sum of _outputs_? Suppose this is a case that Alice has 3 coins and give Bob 2 coins and get 1 coin as change.

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
	#[test]
	fn test_pedersen_demo_sum() {
		let secp = Secp256k1::with_caps(ContextFlag::Commit);

		fn commit(value: u64, blinding: SecretKey) -> Commitment {
			let secp = Secp256k1::with_caps(ContextFlag::Commit);
			secp.commit(value, blinding).unwrap()
		}

		let mut r1 = SecretKey([0;32]);
		let mut r2 = SecretKey([0;32]);
		let mut r3 = SecretKey([0;32]);

		r1.0[31] = 113;
		r2.0[31] = 71;
		r3.0[31] = 42;

		let commit_1 = commit(3, r1);
		let commit_2 = commit(2, r2);
		let commit_3 = commit(1, r3);

		let sum23 = secp.commit_sum(vec![commit_2, commit_3], vec![]).unwrap();

		println!("113*G+3*H:\t{:?}\n 71*G+2*H:\t{:?}\n 42*G+1*H:\t{:?}\nsum last2:\t{:?}",
				 commit_1,
				 commit_2,
				 commit_3,
				 sum23,
		);
	}
```

</p></details>

Running result:

```
$ cargo test test_pedersen_demo_sum -- --nocapture

running 1 test
113*G+3*H:	Commitment(0955e54cd28baa1416c1f795f6ddba1c2d1f760c9d9b515360ef944babe3eea352)
 71*G+2*H:	Commitment(09a5fef4c5c7c61680c032898283035959dd1019ed2fb7a8000e27b4aab9d7cda4)
 42*G+1*H:	Commitment(091c1f29a819b7d3fde56f425692e9cb9a6682ae412a1a1019b3261da6439371e6)
sum last2:	Commitment(0955e54cd28baa1416c1f795f6ddba1c2d1f760c9d9b515360ef944babe3eea352)
```

#### Explain
* `113*G+3*H` is the _input_ commitment of this transaction, which was the _UTXO_(_Unspent Transaction Output_) of Alice before this transaction, so Alice know privacy informations of this commitment: _r=113_ and _v=3_. Except Alice nobody in the world know this privacy _r_.
* `42*G+1*H` is the change _output_ commitment, since in this example Alice only send Bob 2 coins and has 1 coin change return in this transaction.
* `71*G+2*H` is the _output_ commitment of Bob, this commitment becomes Bob's _UTXO_ and Bob is the only owner of this _UTXO_.
As we see, indeed _input_ = _output1_ + _output2_, 1st line `113*G+3*H` result is same as 4th line sum result.

But problem rise here! if transaction goes in this way, Bob is not the ONLY guy who knows the privacy _r_ of _pedersen commitment_ `71*G+2*H`, the sender Alice also knows. Let's discuss it in next demo.

### Third Demo
Still with above case Alice has 3 coins and give Bob 2 coins and get 1 coin as change. In above demo, Alice can easily deduce the private key of the _output_ which Bob got, _**71**_, because Alice can do a simple arithmetic: _**113-42=71**_. So, Bob's money is not safe now, Alice can steal it at any time as she want. If Bob want to set a private key on his owned output which only himself know the key, how to do?

For example, Bob pick a private key _28_ for his owned output.

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
	#[test]
	fn test_pedersen_demo_safe_output() {
		let secp = Secp256k1::with_caps(ContextFlag::Commit);

		fn commit(value: u64, blinding: SecretKey) -> Commitment {
			let secp = Secp256k1::with_caps(ContextFlag::Commit);
			secp.commit(value, blinding).unwrap()
		}

		let mut r1 = SecretKey([0;32]);
		let mut r2 = SecretKey([0;32]);
		let mut r3 = SecretKey([0;32]);
		let mut r4 = SecretKey([0;32]);

		r1.0[31] = 113;
		r2.0[31] = 71;
		r3.0[31] = 42;
		r4.0[31] = 28;

		let input = commit(3, r1);
		let output1 = commit(2, secp.blind_sum(vec![r2, r4], vec![]).unwrap());
		let output2 = commit(1, r3);

		let sum = secp.commit_sum(vec![output1, output2], vec![]).unwrap();

		let excess = secp.commit_sum(vec![output1, output2], vec![input]).unwrap();

		println!("  input=113*G+3*H:\t{:?}\noutput1= 99*G+2*H:\t{:?}\noutput2= 42*G+1*H:\t{:?}\n\toutputs sum:\t{:?}\n\texcess :\t{:?}",
				 input,
				 output1,
				 output2,
				 sum,
				 excess,
		);
	}
```

</p></details>

Running result:

```
$ cargo test test_pedersen_demo_safe_output -- --nocapture

running 1 test
  input=113*G+3*H:	Commitment(0955e54cd28baa1416c1f795f6ddba1c2d1f760c9d9b515360ef944babe3eea352)
output1= 99*G+2*H:	Commitment(0878992a66a47907eefad338908cd0a44941aa4219706a2c9d0de2fa0559863eaa)
output2= 42*G+1*H:	Commitment(091c1f29a819b7d3fde56f425692e9cb9a6682ae412a1a1019b3261da6439371e6)
	outputs sum:	Commitment(092a3de3fe9d03f3da17b6ad335b2d508c64c342176c42fc0f14e2c391b00fff60)
	excess :	Commitment(0955eb67d7b7238a70a7fa6f64d5dc3c826b31536da6eb344dc39a66f904f97968)

```
#### Explain
1. `113*G+3*H` is the _input_ commitment of this transaction, which was the _UTXO_(_Unspent Transaction Output_) of Alice before this transaction, so Alice know privacy informations of this commitment: _r=113_ and _v=3_.
2. `42*G+1*H` is the change _output_ commitment, since in this example Alice only send Bob 2 coins and has 1 coin change return in this transaction.
3. `71` is the simple arithmetic result from `113-42=71`, but in the whole world only Alice know these two values (`113` and `42`), remember? Neither `v` nor `r` can be deduced from _pedersen commitment_ `r*G + v*H`. To create this transaction, Alice must tell Bob this value `71`.
4. `99*G+2*H` is the _output_ commitment of Bob, this commitment becomes Bob's _UTXO_ and Bob is the only owner of this _UTXO_. The value `99` is the simple arithmetic result from `71+28=99`, and `71` is known for Bob just because Alice tell him, `28` is Bob's privacy but Bob himself surely know it.
5. Now, Bob owned _output1_ is safe because only he knows the secret _28_. On last line we see _excess_ which is the total sum of _outputs_ - sum of _inputs_, in this example, this _excess_ = (`99*G+2*H` + `42*G+1*H`) - (`113*G+3*H`) = `28*G + 0*H`. _excess_ is a _public key_ iff the second part of _pedersen commitment_ is `0*H` (i.e. v=0).

**Very Important Note**

* The **step 3** above is the one which brings a most important limitation on _privacy transaction_: **_privacy transaction_ must be a _mutual cooperation procedure_**. Because sender must tell recipient what's the intermediate _r_ (_input_ commitment _r_ minus change _output_ commitment _r_) and what's the exact _v_. We will discuss more about it in a special chapter.

**Question**: Does Bob need keep the secret _71_ together with _28_? or just the sum _99_? since the final _output_ commitment use _r=99_.

Answer: 
* _28_ is the private key which is used to create _output_ commitment `99*G+2*H`, so Bob must keep.
* _99_ is the private key of _output_ commitment `99*G+2*H` itself, so Bob also must keep because he need this _99_ when he want to spend this _output_.
* _71_ is not needed anymore since transaction is done, so no need to keep it. And Bob can deduce it easily because _71=99-28_.

### Fourth Demo
Still with above use case, Is this enough to keep Bob's _output_ commitment `99*G+2*H` safe in the public chain?

No. In cryptography, Bob hold the private key of _28_, but he must sign something with this private key, and publish the signature together with the sign message and his public key (i.e.  _28*G_) on somewhere in this transaction, to prove he is the owner of this _output_. The message can be anything, even an empty string.

And another question, How can Bob prove this money belongs to him?

If Bob can spend this money, the word _spend_ here means use this _output1_ commitment `99*G+2*H` as the input in a new transaction (I will demo how to spend it in next demo), that definitely can prove Bob is the owner of this _output_. 

But if the question is: How to prove this money belongs to Bob without spending it?

There exist a theorical method to prove this _output_ is owned by Bob, just provide the private key of this _pedersen commitment_, i.e. _99_, and the value of this commitment, i.e. _2_, then everybody can verify if this equation is true: _output commitment_ = `99*G+2*H`. 

But of course Bob will not do that! Revealing the privacy info of a _pedersen commitment_ will definitely lose this money because anyone who know it can spend this _output_.

So, to prove Bob has the private key (i.e. _99_) of this _output1_, we also need signature. Bob can leave a _signature_ into above transaction with the transaction _excess_ as the public key and _28_ as the private key. 

**Question**: Why not use _99_ as the private key for signature? which is the private key of that _output_ commitment.

**Answer**: 
* In the usage of a signature, _private key_ is used to sign and _public key_ is used to verify, or in inverse. And _public key_ must be published together with the signature, for the verification purpose. In above transaction, the final _output_ pedersen commitment is `99*G+2*H`, this _output_ commitment is published in the chain and accessible for anybody. But, we notice that `99*G+2*H` is not a _public key_ either in _EC G_ or _EC H_, remember? _r*G+v*H_ is a _public key_ iff _r=0_ or _v=0_.
* And _excess_ is easy to get: _excess_ = sum(_outputs_) - sum(_inputs_). In above example, _excess_ = `99*G+2*H` + `42*G+1*H` - `113*H+2*H` = `28*G+0*H`, so it is a _public key_ in _EC G_, that's why we use _28_ as private key and the _excess_ (`28*G+0*H`) as the _public key_ for this signature.

How to do that? 

Let's add a _signature_:

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
	#[test]
	fn test_pedersen_demo_sign_for_output() {
		let secp = Secp256k1::with_caps(ContextFlag::Commit);

		fn commit(value: u64, blinding: SecretKey) -> Commitment {
			let secp = Secp256k1::with_caps(ContextFlag::Commit);
			secp.commit(value, blinding).unwrap()
		}

		let mut r1 = SecretKey([0;32]);
		let mut r2 = SecretKey([0;32]);
		let mut r3 = SecretKey([0;32]);
		let mut r4 = SecretKey([0;32]);

		r1.0[31] = 113;
		r2.0[31] = 71;
		r3.0[31] = 42;
		r4.0[31] = 28;

		let input = commit(3, r1);
		let output1 = commit(2, secp.blind_sum(vec![r2, r4], vec![]).unwrap());
		let output2 = commit(1, r3);

		let sum = secp.commit_sum(vec![output1, output2], vec![]).unwrap();

		let excess = secp.commit_sum(vec![output1, output2], vec![input]).unwrap();

		println!("  input=113*G+3*H:\t{:?}\noutput1= 99*G+2*H:\t{:?}\noutput2= 42*G+1*H:\t{:?}\n\toutputs sum:\t{:?}\n\texcess :\t{:?}",
				 input,
				 output1,
				 output2,
				 sum,
				 excess,
		);

		// sign it

		let excess = secp.commit_sum(vec![output1, output2], vec![input]).unwrap();

		let mut msg = [0u8; 32];
		thread_rng().fill_bytes(&mut msg);
		let msg = Message::from_slice(&msg).unwrap();

		let sig = secp.sign(&msg, &r4).unwrap();

		let pubkey = excess.to_pubkey(&secp).unwrap();

		println!("\nmsg:\t{:?}\npublic key:\t{:?}\nSignature:\t{:?}",
			msg,
			pubkey,
			sig,
		);

		// check that we can successfully verify the signature with the public key
		if let Ok(_) = secp.verify(&msg, &sig, &pubkey) {
			println!("Signature verify OK");
		} else {
			println!("Signature verify NOK");
		}

	}
```

</p></details>

Running Result:

```
$ cargo test test_pedersen_demo_sign_for_output -- --nocapture

running 1 test
  input=113*G+3*H:	Commitment(0955e54cd28baa1416c1f795f6ddba1c2d1f760c9d9b515360ef944babe3eea352)
output1= 99*G+2*H:	Commitment(0878992a66a47907eefad338908cd0a44941aa4219706a2c9d0de2fa0559863eaa)
output2= 42*G+1*H:	Commitment(091c1f29a819b7d3fde56f425692e9cb9a6682ae412a1a1019b3261da6439371e6)
	outputs sum:	Commitment(092a3de3fe9d03f3da17b6ad335b2d508c64c342176c42fc0f14e2c391b00fff60)
	excess :	Commitment(0955eb67d7b7238a70a7fa6f64d5dc3c826b31536da6eb344dc39a66f904f97968)

msg:	Message(33c3573acbb115e81ad93d2803db39ebadd13d029c1142a871ea42375dcc1294)
public key:	PublicKey(6879f904f9669ac34d34eba66d53316b823cdcd5646ffaa7708a23b7d767eb55c8e33b492f9f68d02d05951cce3b9740852504f48b711e0b4081b5b2476a917d)
Signature:	Signature(b1eda76345c3d344394076bde99045f749c8db727bc2048d66e965db45489d2c9f75e30ede6061394233abd82d30af032d29d10bc2b361783a3f395825bd6005)
Signature verify OK
```

**Note**: The _Public Key_ and _Signature_ showed above is specially in _Big Endian_ format, for the reason of the lib developing history, these didn't follow the _Little Endian_ rule we defined in the beginning. So, as you can see, the _Public Key_ above is in the reverse order of _excess_ for its first 32 bytes (coordinate _X_), that means above _Public Key_ and _excess_ are same thing but in different form (one in _(X,Y)_ coordinate form and another in compressed form).

The above signature has the term name `transaction kernel`, this term is 1st invented by [Ignotus Peverell](https://github.com/ignopeverell) in [Grin](https://github.com/mimblewimble/grin) (1st Mimblewimble implementation) [introduction](https://github.com/mimblewimble/grin/blame/master/doc/intro.md#L209-L210). A `transaction kernel` just need 3 parts:
* message
* excess (it's also a _pedersen commitment_ but with _v=0_, it's also a _public key_ in _EC G_)
* signature

By the way, the [Grin](https://github.com/mimblewimble/grin) project use _fee_ as the message, but here use a random number for message just for demo.

In this way, Bob insert his signature into above transaction, then Bob's easy to prove he has the private key _28_ for this _output_, since the _transaction kernel_ has integrate his _public key_ in it and is published on the chain.

**Note**: Signature has another purpose: for wallet security communication in the transaction mutual cooperation procedure. We will discuss the detail in a special chapter about it.  

**Question**: Why this _transaction kernel_ is not needed to be bound with _output_ commitment?
1. To validate a transaction, we need the _signature_ in the _transaction kernel_ to verify the ownership.
2. As we know, one of the most excellent Mimblewimble feature is the _compressed blockchain history_, that means a lot of _transaction cut-through_ (about this _cut-through_, we will have another chapter to discuss the detail of it).

**Answer**:
* Because we already include the _public key_ into the _transaction kernel_. Without _transaction_'s other info such as _inputs_ and _outputs_, we still can verify the signature in _transaction kernel_.
* And considering the _transaction cut-through_, chain can sum up all the _excess_ of _transaction kernels_, and sum up all the _outputs_ and _inputs_ to validate if chain state is OK, by verifying if this equation is true: sum(_outputs_) - sum(_inputs_) = sum(_excess_). So, even those related _input_ and _outputs_ has been removed from the chain (by _cut-through_), the _transaction kernels_ still need to be there to secure the chain state.
* We will have a special chapter to discuss the _cut-through_.


### Fifth Demo
Still with above use case, How to prove nobody can spend this _output1_ except Bob?

Now let's do a demo about a hacker trying to spend this _output1_ without Bob's private key _28_.

Suppose hacker use _output1_ as his input to send Carol 1 coin:

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
	#[test]
	fn test_pedersen_demo_try_spend_output_without_key() {
		let secp = Secp256k1::with_caps(ContextFlag::Commit);

		fn commit(value: u64, blinding: SecretKey) -> Commitment {
			let secp = Secp256k1::with_caps(ContextFlag::Commit);
			secp.commit(value, blinding).unwrap()
		}

		let mut r1 = SecretKey([0;32]);
		let mut r2 = SecretKey([0;32]);
		let mut r3 = SecretKey([0;32]);
		let mut r4 = SecretKey([0;32]);

		r1.0[31] = 113;
		r2.0[31] = 71;
		r3.0[31] = 42;
		r4.0[31] = 28;

		let input = commit(3, r1);
		let output1 = commit(2, secp.blind_sum(vec![r2, r4], vec![]).unwrap());
		let output2 = commit(1, r3);

		let sum = secp.commit_sum(vec![output1, output2], vec![]).unwrap();

		let excess = secp.commit_sum(vec![output1, output2], vec![input]).unwrap();

		println!("  input=113*G+3*H:\t{:?}\noutput1= 99*G+2*H:\t{:?}\noutput2= 42*G+1*H:\t{:?}\n\toutputs sum:\t{:?}\n\texcess :\t{:?}",
				 input,
				 output1,
				 output2,
				 sum,
				 excess,
		);

		println!("\n\n");

		//-------- simulate a hacker try to spend an output without key and value -------//

		// to spend an output, one must prove he/she know the secret and the value,
		// otherwise like this...

		// output1 is included in the existing blocks
		let new_input = output1;

		let mut new_r1 = SecretKey([0;32]);
		let mut new_r2 = SecretKey([0;32]);
		let mut new_r3 = SecretKey([0;32]);
		let mut new_r4 = SecretKey([0;32]);

		// hacker don't know the real 'r' of input,
		// have to guess or through exhaustive effort (using brute force)
		let guess :u8 = 200;
		new_r1.0[31] = guess;
		new_r2.0[31] = guess-15;	// = r1-r3
		new_r3.0[31] = 15;	// suppose hacker choose 15 as his change output private key
		new_r4.0[31] = 88;	// suppose the recipient choose 88 as his output private key

		let new_output1 = commit(1, secp.blind_sum(vec![new_r2, new_r4], vec![]).unwrap());
		let new_output2 = commit(1, new_r3);

		let new_excess = secp.commit_sum(vec![new_output1, new_output2], vec![new_input]).unwrap();

		println!("  input={}*G+2*H:\t{:?}\noutput1={}*G+1*H:\t{:?}\noutput2= 15*G+1*H:\t{:?}\n\texcess :\t{:?}",
				 guess,
				 new_input,
				 new_r2.0[31] as u64 + new_r4.0[31] as u64,
				 new_output1,
				 new_output2,
				 new_excess,
		);

		let mut msg = [0u8; 32];
		thread_rng().fill_bytes(&mut msg);
		let msg = Message::from_slice(&msg).unwrap();

		let sig = secp.sign(&msg, &new_r4).unwrap();

		let new_pubkey = new_excess.to_pubkey(&secp).unwrap();

		println!("\nmsg:\t{:?}\npublic key:\t{:?}\nSignature:\t{:?}",
				 msg,
				 new_pubkey,
				 sig,
		);

		// check that we can successfully verify the signature with the public key
		if let Ok(_) = secp.verify(&msg, &sig, &new_pubkey) {
			println!("Signature verify OK");
		} else {
			println!("Signature verify NOK");
		}
	}
```

</p></details>

Running Result:

```
$ cargo test test_pedersen_demo_try_spend_output_without_key -- --nocapture

running 1 test
  input=113*G+3*H:	Commitment(0955e54cd28baa1416c1f795f6ddba1c2d1f760c9d9b515360ef944babe3eea352)
output1= 99*G+2*H:	Commitment(0878992a66a47907eefad338908cd0a44941aa4219706a2c9d0de2fa0559863eaa)
output2= 42*G+1*H:	Commitment(091c1f29a819b7d3fde56f425692e9cb9a6682ae412a1a1019b3261da6439371e6)
	outputs sum:	Commitment(092a3de3fe9d03f3da17b6ad335b2d508c64c342176c42fc0f14e2c391b00fff60)
	excess :	Commitment(0955eb67d7b7238a70a7fa6f64d5dc3c826b31536da6eb344dc39a66f904f97968)



  input=200*G+2*H:	Commitment(0878992a66a47907eefad338908cd0a44941aa4219706a2c9d0de2fa0559863eaa)
output1=273*G+1*H:	Commitment(085c880e6cff61225cb0f5f1c00ad911fd9687709f9e56efefafce411da470e6cb)
output2= 15*G+1*H:	Commitment(08fde5dd8cd615bf442f42c96181bd3d3c59e70833f74655d6e24c89451bd86464)
	excess :	Commitment(096d7ef6b17543f8373c573f44e1f389835d89bcbc6062ced36c82df83b8fae859)

msg:	Message(fe9e78e46cf83d8a60d0f9fbaf311a60762165dd73d98cd00854d223150923d2)
public key:	PublicKey(59e8fab883df826cd3ce6260bcbc895d8389f3e1443f573c37f84375b1f67e6d102d71ca0d194bf7bb802d9b95a021c5bca9fe570ca1efdf86894335c30e45cd)
Signature:	Signature(8e08b7b3e01fa0db534c1c566ea122e10aa869c38f64046169a38b755d0f63d2709f55ab7ac18d2dc6fbd3c2925de0ce4bae1f3d96899ccb2e61f89337486063)
Signature verify NOK
```

#### Explain
* `99*G+2*H` is the _input_ commitment of this new transaction, which is the _UTXO_(_Unspent Transaction Output_) of Bob before this transaction, so Hacker don't know privacy informations of this commitment: _r=99_ and _v=2_. 
* Suppose Hacker is using exhaustive effort (brute force) to guess that _r_ and _v_, for example Hacker reach to _r=200_ and _v=2_ (suppose this Hacker is lucky to use a common amount _2_ for the value which is exact the value of this Bob's _UTXO_, in reality this is also not easy because _v_ has 64 bits, but not impossible). So Hacker thought the _input_ maybe is `200*G+2*H`, then he/she try to spend it.
* `15*G+1*H` is the Hacker's change _output_, he/she choose _15_ as the privacy key for this _output_.
* `273*G+1*H` is Carol's _output_, with Carol chosen privacy key _88_ and the total blinding factor _185_ which Hacker tell him/her, _273=185+88_.
* Hacker sign it with his/her private _r=88_
* When we verify it by the _'public key'_ (the real _excess_, i.e. `101*G+0*H`), it will definitely fail (NOK as above demo) because Hacker sign it with _r=88_ instead of the correct _101_.

Note that in practice, the blinding factor _r_ being a private key, it's an extremely large number with 256 bits. So it's impossible for hacker to guess it with exhaustive effort (brute force). Why? Because [brute-forcing a 256-bit key would cost about 10^44 times the GWP(Gross World Product).](https://crypto.stackexchange.com/q/1145/54007)

In this same demo, if it's not a Hacker, but Bob himself who is spending this _output_ `99*G+2*H`, you can easily modify the line `let guess :u8 = 200;` to change `200` to the real private key _99_, then run it again, you will find the result output becomes `Signature verify OK`, that means Bob spend it successfully, Carol got the money.



