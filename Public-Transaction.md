As discussed in [[Commitment w/t Range Proof|Commitment-without-Range-Proof]], a _public transaction_ can be defined in this form:
```
(ri*G+0*H) + excess'+ (offset*G+(vi-vor-voc-fee)*H) = (roc*G+0*H) + (ror*G+0*H)
```
And this one doesn't have any practical meaning, since all the _inputs_ and _outputs_ are just _public key_ (i.e. address like Bitcoin). And since all the values are transparently public, the separated `excess'` and `offset` are no more useful and can be merged. Let's re-design above equation:
```
ri*G + excess = roc*G + ror*G
vi=vor+voc+fee
```

(To Be Continued)