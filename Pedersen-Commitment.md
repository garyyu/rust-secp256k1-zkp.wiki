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

Let's take a look at what's the exact value of _G_ and _H_ (in this _rust-secp256k1-zkp_ library):
* _G_ definition is [here](https://github.com/garyyu/rust-secp256k1-zkp/blob/9a12a206c79a7fe22c15beac279e58c99784b0f8/src/constants.rs#L73-L87), and the **compressed form** of _G_ at [here](https://github.com/garyyu/rust-secp256k1-zkp/blob/master/src/constants.rs#L89-L96)
* _H_ definition is [here](https://github.com/garyyu/rust-secp256k1-zkp/blob/9a12a206c79a7fe22c15beac279e58c99784b0f8/src/constants.rs#L89-L96) in compressed form.

**Note**:
 
* An _EC_ defined as follows: 

    {(x,y)∈ℝ^2 | y^2=x^3+ax+b, 4a^3+27b^2≠0} ∪ {0} 

We denote our [point at infinity](https://en.wikipedia.org/wiki/Point_at_infinity) with the symbol 0 (zero). So a point in _EC_ has (_X_,_Y_) coordinates, that's why we see _GENERATOR_X_ and _GENERATOR_Y_ in above links, which are X and Y coordinate of the generator _G_.

* According to [Bitcoin WiKi](https://en.bitcoin.it/wiki/Secp256k1), above _EC_ base point _G_ is same as Bitcoin.

* About **compressed form** of _EC_ point. The EC point (_X_, _Y_) serialization is _04_+_X_+_Y_ as uncompressed, and (_02_+_X_ as compressed if _Y_ is even), and (_03_+_X_ as compressed if _Y_ is odd).

## Run Code to Check

Let's check it by run a _Rust_ test:
```
$ git clone https://github.com/garyyu/rust-secp256k1-zkp.git
$ cd rust-secp256k1-zkp
$ cargo test test_show_g_and_h -- --nocapture
```
The code and the run outputs:
```Rust
	#[test]
	fn test_show_g_and_h() {

		println!("G:\n\tX={:02x?}\n\tY={:02x?}\nH:\n\t{:02x?}",
                 SecretKey(constants::GENERATOR_X),
                 SecretKey(constants::GENERATOR_Y),
                 Commitment(constants::GENERATOR_H),
		);
	}

```

```
running 1 test
G:
	X=SecretKey(79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798)
	Y=SecretKey(483ada7726a3c4655da4fbfc0e1108a8fd17b448a68554199c47d08ffb10d4b8)
H:
	Commitment(1150929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0)
test pedersen::tests::test_show_g_and_h ... ok
```

## More Interesting Demos
Now, let's do some more interesting demos.

### First Demo
What will _Pedersen Commitment_ `r*G + v*H` look like if _r=0_ and _v=1,2,3..._?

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

```
$ cargo test test_pedersen_zero_r -- --nocapture

running 1 test
0*G+1*H:	Commitment(0950929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0)
0*G+2*H:	Commitment(08fad265e0a0178418d006e247204bcf42edb6b92188074c9134704c8686eed37a)
0*G+3*H:	Commitment(085ef47fcde840a435e831bbb711d466fc1ee160da3e15437c6c469a3a40daacaa)
test pedersen::tests::test_pedersen_zero_r ... ok
```

### Second Demo
If an _input_ commitment is `113*G + 3*H`, and it connects to two _output_ commitment: `71*G + 2*H` and `42*G + 1*H`, that means these 2 outputs _spent_ that 1 input, does the _input_ equal to sum of _outputs_? Suppose this is a case that Alice has 3 coins and give Bob 2 coins and get 1 coin as change.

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

```
$ cargo test test_pedersen_demo_sum -- --nocapture

running 1 test
113*G+3*H:	Commitment(0955e54cd28baa1416c1f795f6ddba1c2d1f760c9d9b515360ef944babe3eea352)
 71*G+2*H:	Commitment(09a5fef4c5c7c61680c032898283035959dd1019ed2fb7a8000e27b4aab9d7cda4)
 42*G+1*H:	Commitment(091c1f29a819b7d3fde56f425692e9cb9a6682ae412a1a1019b3261da6439371e6)
sum last2:	Commitment(0955e54cd28baa1416c1f795f6ddba1c2d1f760c9d9b515360ef944babe3eea352)
test pedersen::tests::test_pedersen_demo_sum ... ok
```
As we see, indeed _input_ = _output1_ + _output2_, 1st line `113*G+3*H` result is same as 4th line sum result.

### Third Demo
Still use above case Alice has 3 coins and give Bob 2 coins and get 1 coin as change. In above demo, Alice can easily deduce the private key of the _output_ which Bob got, _**71**_, because Alice can do a simple arithmetic: _**113-42=71**_. So, Bob's money is not safe now, Alice can steal it at any time as she want. If Bob want to set a private key on his owned output which only himself know the key, how to do?

For example, Bob pick a private key _28_ for his owned output.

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

		let commit_1 = commit(3, r1);
		let commit_2 = commit(2, secp.blind_sum(vec![r2, r4], vec![]).unwrap());
		let commit_3 = commit(1, r3);

		let sum23 = secp.commit_sum(vec![commit_2, commit_3], vec![]).unwrap();

		println!("  input=113*G+3*H:\t{:?}\noutput1= 99*G+2*H:\t{:?}\noutput2= 42*G+1*H:\t{:?}\n\tsum last2:\t{:?}",
				 commit_1,
				 commit_2,
				 commit_3,
				 sum23,
		);
	}
```

```
$ cargo test test_pedersen_demo_safe_output -- --nocapture

running 1 test
  input=113*G+3*H:	Commitment(0955e54cd28baa1416c1f795f6ddba1c2d1f760c9d9b515360ef944babe3eea352)
output1= 99*G+2*H:	Commitment(0878992a66a47907eefad338908cd0a44941aa4219706a2c9d0de2fa0559863eaa)
output2= 42*G+1*H:	Commitment(091c1f29a819b7d3fde56f425692e9cb9a6682ae412a1a1019b3261da6439371e6)
	sum last2:	Commitment(092a3de3fe9d03f3da17b6ad335b2d508c64c342176c42fc0f14e2c391b00fff60)
test pedersen::tests::test_pedersen_demo_safe_output ... ok

```

Now, Bob owned _output2_ is safe because only he knows the secret _28_.