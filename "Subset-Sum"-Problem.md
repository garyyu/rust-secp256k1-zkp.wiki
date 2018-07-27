As pointed by _andytoshi_ [here](https://www.reddit.com/r/Bitcoin/comments/4vub3y/mimblewimble_noninteractive_coinjoin_and_better/d61n7yd/) about a **minor mistake** in [Mimblewimple Paper](https://github.com/mimblewimble/docs/wiki/MimbleWimble-Origin):

> I think Voldemort made a minor mistake here -- it's possible to unlink transactions because the original transactions' commitments sum to these "excess" kG, which get included in the block unchanged. If someone can find subsets of inputs and outputs that sum to the original kG values, they can successfully untangle the transactions. (This is the "subset sum" problem, which is NP hard, so maybe it'll take some grinding, but for small transactions it's probably doable.)
>
> There's an easy fix, add a second explicit k' value, construct transactions so that the excess is (k + k')G, and when merging transactions people can directly sum all the k' values. After this summing the transactions really are inseparable.
>
> Posting this here so hopefully it doesn't get lost. :) Not sure where errata should go for an anonymously posted paper.

Now let's do a demo how to split the _excess_ into _(k1+k2)G_. If you're new to [[Confidential Transaction|Confidential-Transaction]], please read it before this.

As _andytoshi_ proposed, a simple fix solution is: publish `k1*G` and `k2`, sign with `k1*G` but make the transaction excess be `(k1 + k2)*G`, and when combining transactions all the `k2` just get added together.

