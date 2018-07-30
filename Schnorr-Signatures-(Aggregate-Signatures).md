**Schnorr Signatures**, a.k.a. **Aggregate Signatures**, or **MgSig**, is invented by _Gregory Maxwell_,_Andrew Poelstra_,_Yannick Seurin_, and _Peter Wuille_. Yes, three of them are the [main contributors](https://github.com/bitcoin/secp256k1/graphs/contributors) of the underlying optimized C library for EC(Elliptic Curve): [secp256k1](https://github.com/bitcoin/secp256k1). This lib is a Rust wrapper around secp256k1.

The paper [Simple Schnorr Multi-Signatures with Applications to Bitcoin](https://eprint.iacr.org/2018/068.pdf) was published on Jan 15, 2018 for first edition.

Schnorr Signatures would help to improve Bitcoin:
* On-chain transaction size is reduced
* Faster validation for each transaction
* Improved privacy for participants of a Multi-Signature wallet

A [BIP](https://github.com/sipa/bips/blob/bip-schnorr/bip-schnorr.mediawiki) is proposed by Pieter Wuille at [Jul 6 2018](https://lists.linuxfoundation.org/pipermail/bitcoin-dev/2018-July/016203.html).

