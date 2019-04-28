## Definition

A _Pedersen Commitment_ can be expressed as:

    r*G + v*H

Where:

* _r_ is a private key used as a **blinding factor**, _G_ is an _**Elliptic Curve**_ (in the remaining part, we will use abbreviation _**EC**_ for it) and their product `r*G` is the public key for _r_ on _G_.
* _v_ is the value of an input or output and _H_ is another _EC_.

Neither _v_ nor _r_ can be deduced, leveraging the fundamental properties of _EC_ Cryptography. 

In the [[confidential transaction|confidential-Transaction]] design, any value in a transaction will be expressed as a _Pedersen Commitment_, to obscure the values of the transaction, and then nobody can deduce the real values from the public chain database (i.e Blockchain).

Because of `r`'s nice function to obscure the `v` of the transaction, `r` get a nice term name **blinding factor**.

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
    * 0b 50929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0

**Note**:

* If no special note, the showed hexadecimal serialization in this wiki always in [**Little Endian**](https://en.wikipedia.org/wiki/Endianness) format, i.e. [**Most Significant Byte**](https://en.wikipedia.org/wiki/Bit_numbering#Most_significant_byte) is showed on left (first). 
 
* An _EC_ defined as follows: 
  * {(x,y)∈ℝ^2 | y^2=x^3+ax+b, 4a^3+27b^2≠0} ∪ {0} 
  * We denote our [point at infinity](https://en.wikipedia.org/wiki/Point_at_infinity) with the symbol 0 (zero). So a point in _EC_ has (_X_,_Y_) coordinates, that's why we see _GENERATOR_X_ and _GENERATOR_Y_ in above links, which are X and Y coordinate of the generator _G_.

* According to [Bitcoin WiKi](https://en.bitcoin.it/wiki/Secp256k1), above _EC_ base point _G_ is same as Bitcoin.

* About **compressed form** of _EC_ point. The EC point (_X_, _Y_) serialization is _04_+_X_+_Y_ as uncompressed, and (_02_+_X_ as compressed if _Y_ is even), and (_03_+_X_ as compressed if _Y_ is odd). But, wait, why above links show the compressed form of _G_ and _H_ has _0x0a_ and _0x0b_ as first byte? instead of _0x02_ or _0x03_.

**Answer** to above question:
* For `G`, refer to the [source code](https://github.com/garyyu/secp256k1-zkp/blob/testnet3/src/modules/generator/main_impl.h#L43-L56)
* For `H`, refer to the [source code](https://github.com/garyyu/secp256k1-zkp/blob/testnet3/src/modules/generator/main_impl.h#L34-L35)
* There's no direct mapping between `02/03` and the `0a/0b` in secp256k1-zkp lib. If Y is [Quadratic Residue](https://github.com/mimblewimble/secp256k1-zkp/blob/master/src/modules/commitment/main_impl.h#L26), it will return `8`, because `9 ^ 1 = 8`; if commitment's 1st byte is odd (i.e. 9), EC [point negation](https://github.com/mimblewimble/secp256k1-zkp/blob/master/src/modules/commitment/main_impl.h#L18).
Quadratic residue is a different concept from Y odd/even. For detail about **quadratic residue**, you can find it in [BIP-Schnorr](https://github.com/sipa/bips/blob/bip-schnorr/bip-schnorr.mediawiki). I pick a short desciption here:
> A product of two numbers is a quadratic residue when either both or none of the factors are quadratic residues. As -1 is not a quadratic residue, and the two Y coordinates corresponding to a given X coordinate are each other's negation, this means exactly one of the two must be a quadratic residue.

## H

*H* is an alternate secp256k1 generator, used in Elements Alpha. It's computed as the hash of the above *G*, DER-encoded with 0x04 (uncompressed pubkey) as its flag byte.

```
G_bytes = '0479be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798483ada7726a3c4655da4fbfc0e1108a8fd17b448a68554199c47d08ffb10d4b8'

H = C.lift_x(int(hashlib.sha256(G_bytes).hexdigest(),16))
```
To check it:

```
$ echo "0479be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798483ada7726a3c4655da4fbfc0e1108a8fd17b448a68554199c47d08ffb10d4b8" | xxd -r -p > G.bin

$ openssl dgst -sha256 G.bin
SHA256(G.bin)= 50929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0
```


## Run Code to Check

Let's check it by run a _Rust_ test:
```
$ git clone --recursive https://github.com/garyyu/rust-secp256k1-zkp.git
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
	Commitment(0b50929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0)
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

But, again, why above commitment show the compressed form of _EC_ point has _0x08_ and _0x9b_ as first byte? instead of _0x02_ or _0x03_.

**Answer** to above question:
* Refer to the [source code](https://github.com/garyyu/secp256k1-zkp/blob/testnet3/src/modules/commitment/main_impl.h#L14-L27), 9 (hex `0x09`) represent _Y_ is even, and 8 (hex `0x08`) represent _Y_ is odd. That's just a hardcoded definition in this _secp256k1-zkp_ lib.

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
What will _Pedersen Commitment_ `r*G + v*H` look like if _r=0_ and _v<0_? And what's the result of `1*G-5*H` + `0*G+5*H`? Does their sum equal `1*G+0*H`?

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
    #[test]
    fn test_pedersen_zero_neg_v() {
        let secp = Secp256k1::with_caps(ContextFlag::Commit);

        fn commit(value: i64, one_or_zero_key: bool) -> Commitment {
            let secp = Secp256k1::with_caps(ContextFlag::Commit);
            let mut blinding = ZERO_KEY;
            if one_or_zero_key {
                blinding = ONE_KEY;
            }

            let v :u64;
            if value >= 0{
                v = value as u64;
                secp.commit(v, blinding).unwrap()
            }else{
                v = -value as u64;
                if blinding != ZERO_KEY {
                    blinding = secp.blind_sum(vec![], vec![blinding]).unwrap();
                }
                let commit = secp.commit(v, blinding).unwrap();
                secp.commit_sum(vec![], vec![commit]).unwrap()
            }
        }

        let commit_1 = commit(-5, false);
        let commit_2 = commit(5, false);

        println!("0*G-5*H:\t{:?}\n0*G+5*H:\t{:?}\n-(0*G-5*H):\t{:?}",
                commit_1,
                commit_2,
                secp.commit_sum(vec![], vec![commit_1]).unwrap(),
        );

        println!("\n");
        let commit_3 = commit(-5, true);
        let commit_4 = commit(5, false);
        let commit_5 = commit(0, true);

        println!("1*G-5*H:\t{:?}\n0*G+5*H:\t{:?}\n1*G+0*H:\t{:?}\nsum first 2:\t{:?}",
                 commit_3,
                 commit_4,
                 commit_5,
                 secp.commit_sum(vec![commit_3, commit_4], vec![]).unwrap(),
        );
    }
```

</p></details>
Running result:

```
$ cargo test test_pedersen_zero_neg_v -- --nocapture

running 1 test
0*G-5*H:	Commitment(089e431be0851721f9ce35cc0f718fce7d6d970e3ddd796643d71294d7a09b554e)
0*G+5*H:	Commitment(099e431be0851721f9ce35cc0f718fce7d6d970e3ddd796643d71294d7a09b554e)
-(0*G-5*H):	Commitment(099e431be0851721f9ce35cc0f718fce7d6d970e3ddd796643d71294d7a09b554e)


1*G-5*H:	Commitment(09b218ddacb34d827c71760e601b41d309bc888cf7e3ab7cc09ec082b645f77e5a)
0*G+5*H:	Commitment(099e431be0851721f9ce35cc0f718fce7d6d970e3ddd796643d71294d7a09b554e)
1*G+0*H:	Commitment(0879be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798)
sum first 2:	Commitment(0879be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798)
```

### Third Demo
What's the calculation complexity of a _Pedersen Commitment_? Let's have a benchmark test.

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
    #[test]
    fn bench_generator_h_efficiency() {
        const PC_LENGTH: usize = 1000_000;

        let secp = Secp256k1::with_caps(ContextFlag::Commit);

        /// Generator H' (as compressed curve point (3))
        const GENERATOR_H_V2 : [u8;33] = [
            0x0a,
            0x50, 0x92, 0x9b, 0x74, 0xc1, 0xa0, 0x49, 0x54,
            0xb7, 0x8b, 0x4b, 0x60, 0x35, 0xe9, 0x7a, 0x5e,
            0x07, 0x8a, 0x5a, 0x0f, 0x28, 0xec, 0x96, 0xd5,
            0x47, 0xbf, 0xee, 0x9a, 0xce, 0x80, 0x3a, 0xc0
        ];

        // Creates a pedersen commitment, with another 'H'
        fn commit_v2(secp: *const Secp256k1, value: u64, blind: SecretKey) -> Option<Commitment> {

            let mut commit = [0; 33];

            unsafe {
                if (*secp).caps != ContextFlag::Commit {
                    return None;
                }

                ffi::secp256k1_pedersen_commit(
                    (*secp).ctx,
                    commit.as_mut_ptr(),
                    blind.as_ptr(),
                    value,
                    GENERATOR_H_V2.as_ptr(),
                    constants::GENERATOR_G.as_ptr(),
                )
            };

            Some(Commitment(commit))
        }

        let mut r = SecretKey([0;32]);
        thread_rng().fill_bytes(&mut r.0);
        let value: u64 = 12345678;

        //--- H1

        let now = SystemTime::now();

        for i in 1..PC_LENGTH+1 {
            let _commit = secp.commit(value+i as u64, r);
        }

        if let Ok(elapsed) = now.elapsed() {
            let used_time = elapsed.as_secs();
            println!("spent time:\t{}(s)/({} pedersen commitment with H1)", used_time, PC_LENGTH);
        }

        //--- H2

        let now = SystemTime::now();

        for i in 1..PC_LENGTH+1 {
            let _commit = commit_v2(&secp, value+i as u64, r);
        }

        if let Ok(elapsed) = now.elapsed() {
            let used_time = elapsed.as_secs();
            println!("spent time:\t{}(s)/({} pedersen commitment with H2)", used_time, PC_LENGTH);
        }
    }
```

</p></details>
Running result:

```
$ cargo test --release bench_generator_h_efficiency -- --nocapture

running 1 test
test bench::tests::bench_generator_h_efficiency ...
spent time:	252(s)/(1000000 pedersen commitment with H1)
spent time:	252(s)/(1000000 pedersen commitment with H2)
```

Now let's go the [[Confidential Transaction|Confidential-Transaction]] to see what magic things _Pedersen Commitment_ can bring!