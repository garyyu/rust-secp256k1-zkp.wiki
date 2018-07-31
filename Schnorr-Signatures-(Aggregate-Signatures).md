**Schnorr Signatures**, a.k.a. **Aggregate Signatures**, or **MuSig**, is invented by _Gregory Maxwell_,_Andrew Poelstra_,_Yannick Seurin_, and _Peter Wuille_. Yes, three of them are the [main contributors](https://github.com/bitcoin/secp256k1/graphs/contributors) of the underlying optimized C library for EC(Elliptic Curve): [secp256k1](https://github.com/bitcoin/secp256k1). This _rust-secp256k1-zkp_ lib is a Rust wrapper around secp256k1.

The paper [Simple Schnorr Multi-Signatures with Applications to Bitcoin](https://eprint.iacr.org/2018/068.pdf) was published on Jan 15, 2018 for first edition.

Schnorr Signatures would help to improve Bitcoin:
* On-chain transaction size is reduced
* Faster validation for each transaction
* Improved privacy for participants of a Multi-Signature wallet

A [BIP](https://github.com/sipa/bips/blob/bip-schnorr/bip-schnorr.mediawiki) is proposed by Pieter Wuille at [Jul 6 2018](https://lists.linuxfoundation.org/pipermail/bitcoin-dev/2018-July/016203.html).

### A Quick Recap on ECDSA
A quick recap on ECDSA(Elliptic Curve Digital Signature Algorithm) which is used on current Bitcoin implementation, and widely used everywhere since Bitcoin.

To sign a message `m`:
1. Signer select a random integer `k`, `1≤k≤n-1`. Note: `n` is the order of `G`, `n*G=O`([point at infinity](https://en.wikipedia.org/wiki/Point_at_infinity)), and `G` is the base point of an EC.
2. `k*G = (x,y)`, get this EC point's X-Coordinate `x`.
3. `r = x mod n`, if `r=0`, repeat step 1.
4. `k^(-1) mod n`, where `k^(-1)` satisfies `k^(-1) * k mod n = 1`.
5. `e = SHA-1(m)`, get SHA-1 hash of message `m`.
6. `s = k^(-1) * (e + p*r) mod n`, where `p` is signer's private key. If `s=0`, repeat step 1.
7. Done. The signature is `(r,s)`.

One sentence as a brief of above procedure: select a random EC point `R=k*G` and get its x coordinate as `r`, and calculate `{hash(m)+p*r}/k` as `s`.

Then anyone can verify this signature with signer's public key `P = p*G`, by checking EC point `{hash(m)/s}*G + (r/s)*P` has x coordinate equal to `r`.

### Schnorr Signature

Let's take a look at Schnorr Signature.

To sign a message `m`:
1. Select a random EC point `R=k*G`.
2. Calculate `k + {hash(P,R,m)}*p` as `s`, where `p` is signer's private key, `P=p*G` is the public key.
3. Done. The signature is `(R,s)`.

Then anyone can verify this signature with signer's public key `P=p*G`:
1. `s*G = R + hash(P,R,m)*P`
2. Done.

**Note**: To save space, the secp256k1 lib take the signature format as `(s,r)` instead of `(R,s)`, where `r` is the x-coordinate of EC point `R`. `(s,r)` is 64 bytes which is then same as ECDSA signature.

**TODO**: To check the detail about how secp256k1 can only use `r` instead of `R`.

Compare to ECDSA, Schnorr Signature is much simple and less calculation. In ECDSA, the signature verification calculation need one inversion `1/s` and two multiplications on EC points, and these are very complex computation. 

An exciting thing in Schnorr Signature: the equation `s*G = R + hash(P,R,m)*P` is linear! That means, for multiple signatures, we can add or subtract each other but still stay valid! This bring some very good features.

### Signature Aggregation (Batch Verification)

The 1st nice feature it will bring is _batch verification_: for 1000 signatures, we don't need calculate 2000 multiplications on EC points, just 2 points multiplications and 1000 points addition plus 2000 arithmetic addition, since `sum(s)*G = sum(R) + sum{hash(P,R,m)}*P`. _Batch verification_ save a lot of computation.

We still need to know all the public keys (each `R` and each `P`), but at least all the signatures in the block can take only ONE `sum(s)` (32 bytes). Signature aggregation can be done by a miner and save a lot of space in the block.

### Key Aggregation

We can use a pair of private keys (p1,p2) and generate a shared signature:

To sign a message `m`:
1. Select two random EC points `R1=k1*G` and `R2=k2*G`, get `R=R1+R2`.
2. Calculate `P=P1+P2`, where `p1` is 1st private key, `P1=p1*G` is 1st public key; `p2` and `P2` for 2nd.
3. Calculate `k1 + {hash(P,R,m)}*p1` as `s1`, calculate `k2 + {hash(P,R,m)}*p2` as `s2`. And `s=s1+s2`.
4. Done. The signature is `(R,s) = (R1+R2,s1+s2)`, for shared public key `P=P1+P2`.

Then anyone can verify this signature with the shared public key `P=P1+P2`:
1. `s*G = R + hash(P,R,m)*P`.
2. Done.

Because
```
   s*G 
 = s1*G                        +   s2*G
 = k1*G + {hash(P,R,m)}*p1*G   +   k2*G + {hash(P,R,m)}*p2*G
 = R1+{hash(P,R,m)}*P1         +   R2+{hash(P,R,m)}*P2
 = (R1+R2) + {hash(P,R,m)}*(P1+P2)
 = R + {hash(P,R,m)}*P
```


## Interesting Demos
Now, let's do some interesting demos on these.

### First Demo: Efficient Computation

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
```

</p></details>
Running result:

```
```











