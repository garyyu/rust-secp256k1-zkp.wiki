BLS([Boneh-Lynn-Shacham](https://www.iacr.org/archive/asiacrypt2001/22480516.pdf)) signatures was invented by _Dan Boneh_, _Ben Lynn_, and _Hovav Shacham), and their paper was published in 2001.

**Note**: we can’t use any elliptic curve for BLS (in particular, standard Bitcoin curve secp256k1 doesn’t work for BLS). In BLS, we have to use very special curves from “pairing-friendly” family.

BLS also has all those nice features which Schnorr Signatures brings: Signature Aggregation, Key Aggregation, etc. But unfortunately, BLS has an obvious drawback which prevent it from widely adopted: computation efficiency! BLS signature verification is order of magnitude harder than ECDSA. 

Unlike BLS, Schnorr signatures are very efficient — they can be validated all together and this process is factor of 3 more efficient than ECDSA, this is a big win factor for Schnorr signatures, at least for now.

[update at 4th Aug. 2018]:

An interesting [BLS Signature Lib in C++](https://github.com/Chia-Network/bls-signatures), has just been started for a few days!



