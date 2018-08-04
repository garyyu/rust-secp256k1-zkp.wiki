As a summary of all previous pages about **_Pedersen Commitment_**, here list some useful formulas which could be reused in other pages frequently.

#### 1. Generic form:
```
r*G + v*H
```
#### 2. Balanced form, with 1 input and 2 outputs:
```
(ri*G + vi*H) = (roc*G + voc*H) + (ror*G + vor*H)
```
where
* `vi` is the input amount
* `voc` is the change output amount
* `vor` is the receiver's output amount

And having:
* `ri = roc + ror`
* `vi = voc + vor`

For convenient writing, we name:
* `roc*G + voc*H` as **_change output_**
* `ror*G + vor*H` as **_receiver output_**.

#### 3. Balanced form with **_fee_**, 1 input and 2 outputs, plus 1 _fee_:
```
(ri*G + vi*H) = (roc*G + voc*H) + (ror*G + vor*H) + (0*G + fee*H)
```
And having
* `vi = voc + vor + fee`

#### 4. Balanced form with **_excess_**, 1 input and 2 outputs, plus 1 _fee_:
```
(ri*G + vi*H) + excess = (roc*G + voc*H) + (ror*G + vor*H) + (0*G + fee*H)
```
where
* `excess = re*G`, `re` is the secret for **_receiver output_**

#### 5. Balanced form with **_excess_** and **_offset_**, 1 input and 2 outputs, plus 1 **_fee_**:
```
(ri*G + vi*H) + (excess'+ offset*G) = (roc*G + voc*H) + (ror*G + vor*H) + (0+fee*H)
```
where splitting normal **_excess_** into 2 parts:
* `excess'`, a more popular name **_public excess_**, because it's published into **_transaction kernel_** as the public key for signature.
* `offset`, also named as **_kernel offset_**. It's published into **_transaction_** transparently, and miner sum all the **_offset_** of a block as **_total kernel offset_** and put it into block header.

And finally having these relations among them:
* `vi = voc + vor + fee`
* `excess' = (roc-ri-offset)*G + ror*G`, this is very useful for calculating **_public excess_**
* `change_output + receiver_output + (-offset*G + fee*H) = input + excess'`, this is the final form to check the balance. where:
  * `change_output = roc*G + voc*H`
  * `receiver_output = ror*G + vor*H`
  * `-offset*G + fee*H`, a special commitment only for balance checking
  * `input = ri*G + vi*H`

In the mutual coordination procedure of a confidential transaction, the sender tell receiver `(roc-ri-offset)*G` which is just one public key, without any private info leaking; the receiver generate secret `ror` and send **_public excess_** as the public key, also without any private info leaking.

 

