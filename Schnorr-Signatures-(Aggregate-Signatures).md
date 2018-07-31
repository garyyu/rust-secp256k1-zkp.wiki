**Schnorr Signatures**, a.k.a. **Aggregate Signatures**, or **MgSig**, is invented by _Gregory Maxwell_,_Andrew Poelstra_,_Yannick Seurin_, and _Peter Wuille_. Yes, three of them are the [main contributors](https://github.com/bitcoin/secp256k1/graphs/contributors) of the underlying optimized C library for EC(Elliptic Curve): [secp256k1](https://github.com/bitcoin/secp256k1). This lib is a Rust wrapper around secp256k1.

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
1. Select a random EC point `R=k*G` and get its x coordinate as `r`.
2. Calculate `k + {hash(P,R,m)}*p` as `s`, where `p` is signer's private key, `P=p*G` is the public key.
3. Done. The signature is `(R,s)`.

Then anyone can verify this signature with signer's public key `P=p*G`:
1. `s*G = R + hash(P,R,m)*P`
2. Done.

Compare to ECDSA, Schnorr Signature is much simple and less calculation. In ECDSA, the signature verification calculation need one inversion `1/s` and two multiplications on EC points, and these are very complex computation. But with Schnorr Signature, the signature verification calculation don't need the inversion `1/s` computation.






