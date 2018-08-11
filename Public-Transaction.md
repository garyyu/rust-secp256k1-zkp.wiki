As discussed in [[Commitment w/t Range Proof|Commitment-without-Range-Proof]], a _public transaction_ can be defined in this form:
```
(ri*G+0*H) + excess'+ (offset*G+(vi-vor-voc-fee)*H) = (roc*G+0*H) + (ror*G+0*H)
```
And this one doesn't have any practical meaning, since all the _inputs_ and _outputs_ are just _public key_ (i.e. address like Bitcoin). And since all the values are transparently public, the separated `excess'` and `offset` are no more useful and can be merged. Let's re-design above equation:
```
ri*G + excess = roc*G + ror*G
vi = vor + voc + fee
```
We still keep `excess` here for the purpose of randomly selecting `roc` for _change output_ (or _change  address_).

Instead of _Schnorr Shared Signature_, we just adopt single signature from the sender, to verify _input_ `ri*G` belongs to this sender. The sum `ri*G + excess` is used for signature public key, and `excess` is randomly selected by sender.

But, wait! Will this be a disaster on that wonderful cut-through feature of [Mimblewimble protocol](https://github.com/fastgrin/grin/blob/master/doc/MIMBLEWIMBLE.md) ?

Yes. Once cut-through happen, the spent _output_ commitment and its related _input_ commitment will be removed, then, a signature with a _input_ commitment as the public key can't verify signature any more!

So, to keep the wonderful cut-through feature, the signature must be bound to _output_ commitment instead of _input_ commitment, since UTXOs never cut-through.

Let's try to give a new design for _public transaction_, more simple than [design in previous page](https://github.com/garyyu/rust-secp256k1-zkp/wiki/Commitment-without-Range-Proof#2-simulation-of-public-transaction).

### 1. New Design of _Public Transaction_ Implementation
```
ri*G + excess = roc*G + ror*G
vi = vor + voc + fee
```
Design:
* Let `xS` and `xR` are private keys of sender and receiver, which are used for _Schnorr Signature_.
* `xG = xSG+xRG` is used as the final signature's public key, this is a typical [[shared signature|Schnorr-Signatures-(Aggregate-Signatures)#key-aggregation]].
* `xS` comes from calculation: `xS = roc - ri`, where `roc` is receiver selected random secret.
* `xR` is the blinding factor of **_receiver output_**.
* The receiver need check the balance by `change_output + receiver_output = input + excess` and `vi-vor-voc-fee=0`, where `excess = xRG + xSG`.
* `kR` and `kS` are secret nonces of receiver and sender. `nonce_sum = kRG + kSG` is used for aggregated _Schnorr Signature_.
* The sign message is `fee || lock_height`.
* Put `excess` (i.e. `xG`) as the _public key_ of the signature in _transaction kernel_ and publish.

<details>
  <summary>Source Code (Click to expand)</summary>
  <p>
<!-- the above p cannot start right at the beginning of the line and is mandatory for everything else to work -->

```Rust
```
</p></details>


And here is the running result:

```
```

(To Be Continued)