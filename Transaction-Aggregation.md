Transaction Aggregation, or _Combination_, is the idea of Mimblewimble protocol. To quote the [original here](https://github.com/fastgrin/grin/blame/master/doc/MIMBLEWIMBLE.md#L130-L135):

> Now, creating transactions in this manner supports OWAS already. To show this,
> suppose we have two transactions that have a surplus k1\*G and k2\*G, and the
> attached signatures with these. Then you can combine the lists of inputs and
> outputs of the two transactions, with both k1\*G and k2\*G to the mix, and
> voilá! is again a valid transaction. From the combination, it is impossible to
> say which outputs or inputs are from which original transaction.

Let's continue using the example in [[Confidential Transaction|Confidential-Transaction]] [[third demo|https://github.com/garyyu/rust-secp256k1-zkp/wiki/Confidential-Transaction#third-demo]] and taking into account the Kernel Offset of [["Subset-Sum" Problem|"Subset-Sum"-Problem]].

Suppose we have 2 transactions. And for 1st transaction, it's the case that Alice spend 3 coins to send Bob 2 coins and get 1 coins change. In this transaction, we have:
* 1 _input_ commitment: `113*G+3*H`, the original _UTXO_ of Alice, used in this transaction as the _input.
* 2 _output_ commitments: `42*G+1*H` (the change of Alice), and `99*G+2*H` (the _output_ for Bob).
* 1 _transaction kernel_, which include 3 parts:
  * msg (a random number in this example).
  * excess (`13*G`, i.e. `k1*G`, after splitting the key `k = k1 + k2`, see detail in [["Subset-Sum" Problem|"Subset-Sum"-Problem]]).
  * signature (with private key: `13`, i.e. `k1` see detail in [["Subset-Sum" Problem|"Subset-Sum"-Problem]]).
* offset: `15`, i.e. `k2`. Note: `k=k1+k2=28`.

For 2nd transaction, suppose a case that Carol spend 10 coins to send David 6 coins and get 4 coins change. In this transaction, we have:
* 1 _input_ commitment: `205*G+10*H`, the original _UTXO_ of Carol, used in this transaction as the _input.
* 2 _output_ commitments: `68*G+4*H` (the change of Carol), and `216*G+6*H` (the _output_ for David).
* 1 _transaction kernel_, which include 3 parts:
  * msg (a random number in this example).
  * excess (55*G, i.e. k1*G, after splitting the key `k = k1 + k2`).
  * signature (with private key: `55`, i.e. `k1`).
* offset: `24`, i.e. `k2`. Note: `k=k1+k2=79`.

Now, according to _combination_ idea of Mimblewimble protocol, we mix all these and check if it's still a valid 'transaction' (**two** transactions are combined as **one** _Aggregated Transaction_!)


