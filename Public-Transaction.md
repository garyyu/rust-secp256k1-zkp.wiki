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

(To Be Continued)