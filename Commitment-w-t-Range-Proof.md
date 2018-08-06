As discussed in [[Range Proof|Range-Proof]], because of pedersen commitment's good obscuring feature, it's easy to create a fraud transaction like `3 = (-100) + 103`. So normally each output commitment must have a range proof published together with it.

The drawback of this technology is the range proof size is quite big, even with bullet proof, each proof need 675 bytes (read this [[Rang Proof Demo|Range-Proof#a-simple-demo-about-creating-a-range-proof]] for detail). A typical transaction size with 1 input and 2 outputs is ~1.6k bytes. Compare to Bitcoin, a typical bitcoin transaction ([example here](https://blockchain.info/tx/7e46a5ea9d9c19cd4d0c3d0a287419d7c1ae13049ac7ab8860b6ee0cec4ead17)) with 1 input and 2 outputs has the size of 225 bytes long. So, this will be the bottleneck of the transaction throughput for the chains which use pedersen commitment scheme.

Then, the question is, Is there any possibility to use pedersen commitment without range proof?

Let's take a look again into the practical balanced form of pedersen commitment, with excess and offset, 1 input and 2 outputs, plus 1 fee:
```
(ri*G + vi*H) + (excess'+ offset*G) = (roc*G + voc*H) + (ror*G + vor*H) + (0+fee*H)
```
Read [[this|Pedersen-Formulas-Summary]] about the detail of this formula.

To dismiss the output commitment range proof, we give 1st modification on above equation like this:
```
(ri*G+vi*H) + (excess'+offset*G) = (roc*G+0*H) + (ror*G+0*H) + (voc+vor+fee)*H
```
where
* `(voc+vor+fee)*H` means all output values without range proof must be transparently included into the transaction kernel, just like `fee`, both `voc` and `vor` are encoded as transparent parameter, and signed with `excess'`.
* `roc*G+0*H` is the _change output_ commitment.
* `ror*G+0*H` is the _receiver output_ commitment.

But wait! the commitment with the form `r*G+0*H` still need a range proof, to prove the value is not a negative number. Or, we have to prove both _change output_ and _receiver output_ are public key on EC `G`. Let's choose the latter one.

So, we give the 2nd modification:
* Signature with `excess' + roc*G + ror*G` as the public key, instead of `excess'` only.
then, 


But wait! again. As we know, there's a relation for the values:
* `vi = voc+vor+fee`

If we reveal both `voc` and `vor`, the _input commitment_ obscured value `vi` is forcedly revealed! that will be a disaster on the whole system. So, we give the following limitation:
* 1st limitation: if `vi` is included in _input commitment_ `ri*G + vi*H1`, `voc` must be included into _change output_ `roc*G + voc*H`

### Summary
To summarize the above analysis, we conclude 2 types of _pedersen commitment w/t range proof_:
1. `(ri*G+vi*H) + (excess'+offset*G) = (roc*G+voc*H) + (ror*G+0*H) + (vor+fee)*H`
2. `(ri*G+0*H) + excess'+ (offset*G+(vi-vor-fee)*H) = (roc*G+voc*H) + (ror*G+0*H)`

The 1st type commitment is useful for an use case that the sender want to generate a **_public output_** for example as a donation, but still have confidential protection on the _input commitment_ and the _change output_.

The 2nd type commitment will gain a lot (~8 times) on the chain throughput, with a loss on the transaction confidentiality, but still feasible to transaction cut-through (merging transactions across blocks, one of the excellent features of Mimblewimble protocol, for a compressed blockchain history).

We can name the 2nd type commitment as **_public transaction_**, in contrast with **_confidential transaction_**. The _public transaction_ is more popular for small high-frequency daily transaction. Thanks for dismissing the range proof, when we gain the higher throughput capacity, we could have another attractive gain: a much lower transaction fee for _public transaction_ than _confidential transaction_, up to ~1/8.

### Simulation

For the convenient writing, Let's define 2 types of _commitment_:
1. normal one: `r*G + v*H`, this _commitment_ will be encoded as 33 bytes (refer to [[Pedersen Commitment Demos|Pedersen-Commitment#more-interesting-demos]] for detail)
2. special one: `r*G || v`, this one will be encoded as 33 bytes + 8 bytes, bind 8 bytes transparent _value_ with 33 bytes commitment.

#### Simulation of _Public Output_

#### Simulation of _Public Transaction_

 

(To Be Continued)

