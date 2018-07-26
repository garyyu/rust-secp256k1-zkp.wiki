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
The outputs will be:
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

First one, what will _Pedersen Commitment_ `r*G + v*H` look like if _r=0_ and _v=1,2,3..._?
```
$ cargo test test_pedersen_zero_r -- --nocapture

running 1 test
0*G+1*H:	Commitment(0950929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0)
0*G+2*H:	Commitment(08fad265e0a0178418d006e247204bcf42edb6b92188074c9134704c8686eed37a)
0*G+3*H:	Commitment(085ef47fcde840a435e831bbb711d466fc1ee160da3e15437c6c469a3a40daacaa)
test pedersen::tests::test_pedersen_zero_r ... ok
```

 