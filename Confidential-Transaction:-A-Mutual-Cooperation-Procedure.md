As pointed in [[Confidential Transaction|Confidential-Transaction]] second demo, the confidential transaction must be a mutual cooperation procedure. In this page, let's have a close view on this _mutual_ procedure.

As a good start, let's reuse an existing [transaction workflow](https://github.com/mimblewimble/grin/blob/master/doc/wallet/transaction/basic-transaction-wf.png) as the reference procedure, and then here we can mainly focus on a working demo for this workflow, step by step. The unrelated steps will be skipped.

#### Round 1

On sender side:
1. Create Transaction **UUID** (for reference and maintaining correct state)
2. Set **lock_height** for transaction kernel (current chain height)
3. Select **inputs** using desired selection strategy
4. Create **change_output** 
5. Select blinding factor for **change_output**
6. Create lock function **sF** that locks **inputs** and stores **change_output** in wallet and identifying wallet transaction log entry **TS** linking **inputs + outputs** (Not executed at this point)
7. Calculate **tx_weight**: MAX(-1 * **num_inputs** + 4 * **num_change_outputs** + 1, 1) (+1 covers a single output on the receiver's side)
8. Calculate **fee**:  **tx_weight** * 1_000_000 nG
9. Calculate total blinding excess sum for all inputs and outputs **xS** (private scalar)
10. Select a random nonce **kS1** (private scalar)
11. Subtract random value **oS** from **kS1** to create kernel offset **oS**. Calculate **kS** = **kS1** - **oS**
12. Multiply **xS** and **kS** by generator G to create public curve points **xSG** and **kSG**
13. Add values to **Slate** for passing to other participants: **UUID, inputs, change_outputs, fee, amount, lock_height, kSG, xSG, oS**

#### Round 2

On receiver side:
1. Check fee against number of **inputs**, **change_outputs** +1 * **receiver_output**)
2. Create **receiver_output**
3. Choose random blinding factor for **receiver_output** **xR** (private scalar)
4. Calculate message **M** = **fee | lock_height**
5. Choose random nonce **kR** (private scalar)
6. Multiply **xR** and **kR** by generator G to create public curve points **xRG** and **kRG**
7. Compute Schnorr challenge **e** = SHA256(**M** | **kRG** + **kSG**)
8. Compute Recipient Schnorr signature **sR** = **kR** + **e** * **xR**
9. Add **sR, xRG, kRG** to **Slate**
10. Create wallet output function **rF** that stores **receiver_output** in wallet with status "Unconfirmed" and identifying transaction log entry **TR** linking **receiver_output** with transaction.

#### Final Round

On sender side:
1. Calculate message **M** = **fee | lock_height**
2. Compute Schnorr challenge **e** = SHA256(**M** | **kRG** + **kSG**)
3. Verify **sR** by verifying **kRG** + **e** * **xRG** = **sRG**
4. Compute Sender Schnorr signature **sS** = **kS** + **e** * **xS**
5. Calculate final signature **s** = (**sS**+**sR**, **kSG**+**kRG**)
6. Calculate public key for **s**: **xG** = **xRG** + **xSG**
7. Verify **s** against excess values in final transaction using **xG**
8. Create Transaction Kernel Containing:
   * Signature **s**
   * Public key **xG**
   * **fee**
   * **lock_height**
   * excess value **oS**
