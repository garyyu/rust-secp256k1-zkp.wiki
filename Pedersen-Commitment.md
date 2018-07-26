A value in a transaction can then be expressed as:

    r*G + v*H

Where:

* _r_ is a private key used as a blinding factor, _G_ is an elliptic curve and
  their product `r*G` is the public key for _r_ on _G_.
* _v_ is the value of an input or output and _H_ is another elliptic curve.

Neither _v_ nor _r_ can be deduced, leveraging the fundamental properties of Elliptic
Curve Cryptography. `r*G + v*H` is called a _Pedersen Commitment_.

Let's take a look at what's the exact value of G and H (in Grin project):
* `G` definition is [here](https://github.com/garyyu/rust-secp256k1-zkp/blob/9a12a206c79a7fe22c15beac279e58c99784b0f8/src/constants.rs#L73-L87)
* `H` definition is [here](https://github.com/garyyu/rust-secp256k1-zkp/blob/9a12a206c79a7fe22c15beac279e58c99784b0f8/src/constants.rs#L89-L96)

**Note**:
 
A elliptic curve defined as follows: 

    {(x,y)∈ℝ^2 | y^2=x^3+ax+b, 4a^3+27b^2≠0} ∪ {0} 
We denote our point at infinity with the symbol 0 (zero) - a [point at infinity](https://en.wikipedia.org/wiki/Point_at_infinity) (also known as ideal point) is also part of the curve. So we know a point in elliptic curve has (X,Y) coordinates, that's why we see `GENERATOR_X` and `GENERATOR_Y` in above links, which are X and Y coordinate of the generator `G`.

And let's check it by run a `Rust` test:


