# ![iCKB](./logo.png)

## How iCKB Works

iCKB is CKB deposited in the Nervos DAO, as a token you can hold, send and trade. It keeps earning Nervos DAO compensation the whole time.

- **A shared pool:** a Nervos DAO deposit of your own can only leave at the end of a cycle of about 30 days. iCKB puts all deposits into one pool, where they end their cycles on different days.
- **CKB to iCKB:** your CKB joins the pool and you get iCKB for it.
- **iCKB to CKB:** you don't wait for a deposit of your own. You take the CKB of a pool deposit that is ending its cycle, or you trade with someone who holds CKB, using a [limit order](#limit-order-script).
- **Compensation in the rate:** your amount of iCKB stays the same, while each iCKB is worth a little more CKB every day.

The rules are programs on Nervos L1 that [nobody can change](#non-upgradable-deployment), not even their author. They have been [audited](#audit).

For a spoken introduction, Jordan Mack explains iCKB in less than 7 minutes on [Hashing it Out](https://www.youtube.com/watch?v=CcFFuenup38&t=781s). To convert, use [NervDAO](https://nervdao.com/#ickb) or the [iCKB DApp](https://ickb.org).

The rest of this page is the protocol specification: the [problem](#problem), the [solution](#enter-ickb), the [protocol](#ickbckb-exchange-rate-idea), its [limit orders](#limit-order-script), the [audit](#audit) and the [deployment](#non-upgradable-deployment).

## Problem

The Nervos DAO is a core smart contract of Nervos Layer 1 (L1). A CKB holder can lock their CKB in the Nervos DAO in exchange for a receipt of that specific deposit. Every 180 epochs (about 30 days) the depositor can exchange the receipt to unlock the deposit plus accrued compensation. Until then, the CKB is locked and illiquid.

## Untapped Potential

A liquid form of Nervos DAO deposits opens uses that locked CKB cannot serve:

- CKB-based [Initial Stake Pool Offerings](https://web.archive.org/web/20241007164238/https://www.meld.com/ispo) (ISPO), where users back early stage projects without giving up their deposits.
- Community voting with funds locked in the Nervos DAO.
- A value-accruing asset for L1, L2 and bridge applications, so their users keep earning Nervos DAO compensation on top of what those applications pay.

It also lifts the main cost of the Nervos DAO: holders keep their CKB liquid while it stays protected from secondary issuance.

## Enter iCKB

The **inflation-protected CKB** (iCKB) is a Nervos L1 [xUDT token](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0052-extensible-udt/0052-extensible-udt.md) that protects holders from [Nervos secondary issuance inflation](https://www.nervos.org/knowledge-base/understanding_nervos_ckb_issuance_model#secondary_issuance) as the Nervos DAO does, while staying liquid.

iCKB tokenizes Nervos DAO deposits, but the protocol owns all the CKB deposits and keeps them in one pool. So deposits and withdrawals are shared: anyone can withdraw from any pool deposit, not only their own.

This protocol aims to solve two problems with Nervos DAO:

- CKB locked in the Nervos DAO stays liquid, because iCKB works as a normal currency.
- iCKB can be converted back to CKB without waiting for the deposit of the user: a withdrawal can use any pool deposit, so the soonest-maturing ones return CKB soonest. A limit order covers any remainder, as [Exit Under Low Liquidity](#exit-under-low-liquidity) shows.

As a [water mill](https://tenor.com/view/water-wheel-mill-gif-19806697) has many distinct buckets, each at different wheel positions, in which the water is:

- Collected
- Maintained
- Released

In the same way, the protocol can have many distinct deposits, each of them constantly moving at different stages of maturity:

- **Collected:** users deposit CKB and receive iCKB.
- **Maintained:** deposits accrue compensation in the Nervos DAO.
- **Released:** a user who wants CKB for iCKB can request withdrawal from any deposit. The deposits whose 180-epoch cycle ends soonest return CKB soonest.

The design keeps iCKB as simple, robust and neutral as possible. The protocol lives completely on Nervos Layer 1. It wraps Nervos DAO transactions: a protocol receipt first tracks a deposit. Later the receipt is converted into its equivalent amount of iCKB.

<a id="diving-into-the-protocol"></a>

## iCKB/CKB Exchange Rate Idea

The iCKB mechanism for wrapping compensation is similar to the [cTokens of Compound](https://docs.compound.xyz/v2/ctokens/). The CKB to iCKB exchange rate is determined by the Nervos DAO accumulated rate recorded in each block header. At the genesis block `1 CKB` is equal to `1 iCKB`. As time passes `1 CKB` is slowly worth less than `1 iCKB` at a rate that matches the issuance from the Nervos DAO. This is because iCKB is gaining value. An easier way to understand this is to think of:

- CKB as inflationary
- iCKB as non-inflationary

Jordan Mack commented on this method:
> That's a clever approach. Thinking of it as iCKB being the base and CKB being what is moving makes it much easier to understand.

The inflation rate of CKB is well defined by the [Nervos DAO compensation rate](https://explorer.nervos.org/charts/nominal-apc) and only depends on:

- [The block concept in L1](https://docs.nervos.org/docs/basics/glossary/#block)
- [The epoch concept in L1](https://docs.nervos.org/docs/basics/glossary/#epoch)
- [The formula itself](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0023-dao-deposit-withdraw/0023-dao-deposit-withdraw.md#calculation)

So the iCKB/CKB exchange rate is always precise, as determined by the formula and the accumulated rate in the block header. This rate is the protocol redemption rate: market prices of iCKB can differ. The only risk to this deterministic peg would be a flaw in the scripts it relies on: iCKB Logic, xUDT or the Nervos DAO script with its node-level rules. [Audits](#audit) reduce this risk.

## Standard Deposit

As bricks build houses of any size, small standard deposits can make up a deposit of any size. This achieves three goals:

- Big deposits, split into standard deposits, increase the overall protocol liquidity.
- With no size mismatch, anybody can withdraw with any deposit.
- It prevents the following form of DoS.

Assume there is no requirement on deposit size, so users choose any size, as in the Nervos DAO. Then an attacker who can borrow enough capital can repeat these two steps:

- Deposit CKB for iCKB in deposits as big as the entirety of their capital.
- Exchange iCKB for smaller CKB deposits.

The only deposits left would be at least as big as the capital of the attacker. Since a Nervos DAO deposit cannot be withdrawn in part, this would hamper the protocol for every other user.

The standard deposit size could be defined in CKB or in iCKB:

- In CKB, deposits made at different times would have different iCKB values because of Nervos DAO compensation, so they would not be interchangeable.
- In iCKB, all standard deposits made at the same block have the same size in both units. Over time the size stays fixed in iCKB and grows slowly in CKB.

The **standard deposit size** is `100,000 iCKB`.

## iCKB/CKB Exchange Rate Calculation

By definition, excluding the occupied capacity of the deposit cell, `100,000 iCKB` equal `100,000 CKB` deposited in the Nervos DAO at the genesis block. The rate at any other block follows from the Nervos DAO formula.

The last formula of the [Calculation section of the Nervos DAO RFC](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0023-dao-deposit-withdraw/0023-dao-deposit-withdraw.md#calculation):
> Nervos DAO compensation can be calculated for any deposited cell. Assuming a Nervos DAO cell is deposited at block `m`, i.e. the `deposit cell` is included at block `m`. One initiates withdrawal and gets phase 1 `withdrawing cell` included at block `n`. The total capacity of the `deposit cell` is `c_t`, the occupied capacity for the `deposit cell` is `c_o`. [...] The maximum withdrawable capacity one can get from this Nervos DAO input cell is:
>
> `( c_t - c_o ) * AR_n / AR_m + c_o`

The [same section](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0023-dao-deposit-withdraw/0023-dao-deposit-withdraw.md#calculation) defines `AR_n`:

> CKB's block header has a particular field named `dao` containing auxiliary information for Nervos DAO's use. Specifically [...] `AR_i`: the current `accumulated rate` at block `i`. `AR_j / AR_i` reflects the CKByte amount if one deposit 1 CKB to Nervos DAO at block `i`, and withdraw at block `j`.

With these constants:

- `c_o = 82 CKB` (occupied cell capacity of a standard deposit cell)
- `c_t = 100,082 CKB` (total cell capacity equals the iCKB-equivalent deposit size plus its occupied capacity)
- `AR_0 = 10 ^ 16` (genesis accumulated rate)

So by depositing `100,082` CKB at block `0`, the **iCKB/CKB exchange ratio** at block `n` is defined as:

- `100,000 iCKB := 100,000 CKB * AR_n / 10 ^ 16` (excluding `82 CKB` of occupied cell capacity)

Conversely, with block `m` as the deposit block and block `0` as the withdrawal block, the Nervos DAO formula gives how much iCKB `100,082` CKB deposited at block `m` are worth:

- `100,000 CKB * 10 ^ 16 / AR_m` (excluding `82 CKB` of occupied cell capacity)

This shows that the iCKB/CKB exchange rate only depends on a few constants and the accumulated rate in the block header of the deposit. The `82 CKB` of occupied capacity is never converted to iCKB: whoever withdraws the deposit receives it on top of the exchange rate.

## Deposit

In Nervos DAO, a deposit is a single transaction in which a CKB holder locks their CKB in exchange for a Nervos DAO receipt of that **specific deposit**.

In iCKB, a deposit is the process in which a CKB holder locks their CKB in exchange for iCKB tokens.

This process can't happen in a single transaction due to a Nervos L1 technical choice: as seen from the [previous section](#ickbckb-exchange-rate-calculation), to mint the iCKB equivalent for a deposit the protocol needs to access the current [`accumulated rate`](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0023-dao-deposit-withdraw/0023-dao-deposit-withdraw.md#calculation), which is in the block header of the deposit. That said, Nervos L1 is [off-chain deterministic](https://web.archive.org/web/20210125144747/https://justjjy.com/Offchain-determinism), so [the current block header cannot be accessed while validating a transaction](https://github.com/nervosnetwork/ckb/blob/f93b498379173353b5804818b33227cc302ffd6a/script/src/syscalls/load_header.rs#L72).

So the protocol splits a deposit into two phases:

1. In the first phase, the CKB holder locks their CKB in exchange for a protocol receipt of the **specific amount deposited**.
2. In the second phase, the block header of the deposit is available, so the protocol receipt can be transformed into iCKB tokens.

## Deposit Phase 1

In this first phase the protocol:

- Transforms input CKB into Nervos DAO deposit cells locked by the iCKB Logic Script, in short a deposit.
- Awards the user a protocol receipt for the deposits, effectively wrapping them.

Since this phase cannot access the header, it cannot strictly require an iCKB-equivalent size for deposits. Still, to keep deposits interchangeable and to prevent a form of DoS, the protocol incentivizes [standard deposits](#standard-deposit).

In particular, deposits bigger than the standard deposit size are actively disincentivized: the user will receive only 90% of the iCKB amount exceeding a standard deposit. The remaining 10% is offered as a discount to whoever is willing to withdraw from the oversized deposits. Additionally, the maximum unoccupied capacity per single deposit is fixed at `1,000,000 CKB`. This upper bound prevents [a certain form of DoS](#standard-deposit), while still leaving enough slack for the standard deposit CKB size to grow for well over a hundred years.

On the other side, deposits smaller than the standard deposit size are intrinsically disincentivized by L1 dynamics. As deposits get smaller they incur a bigger penalty in the form of unaccounted occupied capacity. Additionally, the minimum unoccupied capacity per single deposit is fixed at `1,000 CKB`. This lower bound prevents users from making deposits too detrimental to themselves.

Taking these incentives into consideration, at least 90% of the deposit amount is always converted. The best strategy for a depositor is to split their CKB into standard deposits.

Since having a separate receipt per deposit cell would be capital inefficient, the protocol allows multiple deposits to be accounted for with a single receipt. A receipt accounts for a group of same-size deposits: it holds the unoccupied capacity of one deposit and the number of deposits. A transaction output can hold many receipt cells, even more than one for the same deposit size.

The [deployed Nervos DAO script limits a transaction to `64` output cells](https://github.com/nervosnetwork/ckb-system-scripts/blob/814eb82c44f560dbdad2be97eb85464062920237/c/dao.c#L38-L41).

In the data of a receipt cell:

- The first `4 bytes` store how many deposits with this unoccupied capacity the receipt tracks in the transaction output.
- The next `8 bytes` store the unoccupied capacity of one deposit, its capacity minus its occupied capacity: the actual `deposit_amount`. Several receipts may track different groups of deposits with the same unoccupied capacity.


Summing up, in the first deposit phase, these rules must be followed:

- A **deposit** is defined as Nervos DAO deposit with an iCKB Logic Lock `{CodeHash: iCKB Logic Hash, HashType: Data1, Args: Empty}`.
- A single deposit unoccupied capacity cannot be lower than `1,000 CKB` nor higher than `1,000,000 CKB`.
- A group of same-size deposits must be accounted by a receipt.
- A **receipt** is defined as a cell with iCKB Logic Type `{CodeHash: iCKB Logic Hash, HashType: Data1, Args: Empty}`, the first 12 bytes of cell data are reserved for:
  - `deposit_quantity` keeps track of the quantity of deposits (4 bytes)
  - `deposit_amount` keeps track of the single deposit unoccupied capacity (8 bytes)
- No more than 64 output cells are allowed under the [currently deployed Nervos DAO script](https://github.com/nervosnetwork/ckb-system-scripts/blob/814eb82c44f560dbdad2be97eb85464062920237/c/dao.c#L565-L591).
- CellDeps must contain the [iCKB Dep Group](#non-upgradable-deployment).

Since output locks are not executed, these rules apply only when iCKB Logic runs in the transaction, for example as the type of a receipt. A deposit created without it gets no receipt and so no iCKB: it is effectively a donation to the pool.

**Receipt data molecule encoding:**

```molecule
array Uint32           [byte; 4];
array Uint64           [byte; 8];

struct ReceiptData {
    deposit_quantity:  Uint32,
    deposit_amount:    Uint64,
}
```

**Deposit phase 1 example:**

```yaml
CellDeps:
    - iCKB Dep Group cell
    - ...
Inputs:
    - ...
Outputs:
    - Nervos DAO deposit cell with iCKB Logic Lock:
        Data: 8 bytes filled with zeros
        Type: Nervos DAO
        Lock:
            CodeHash: iCKB Logic Hash
            HashType: Data1
            Args: Empty
    - ...
    - Receipt:
        Data: ReceiptData
            deposit_quantity: Quantity of deposits (4 bytes)
            deposit_amount: Single deposit unoccupied capacity (8 bytes)
        Type:
            CodeHash: iCKB Logic Hash
            HashType: Data1
            Args: Empty
        Lock: A lock that identifies the user
```

## Deposit Phase 2

A receipt accrues compensation and can be used to withdraw, but it is neither liquid nor transferable.

The second phase of the deposit transforms a receipt into its equivalent amount of iCKB tokens, which in turn is both liquid and transferable. This conversion is now possible because the deposit block header is available.

As seen in [iCKB/CKB Exchange Rate Calculation](#ickbckb-exchange-rate-calculation), for each receipt the equivalent amount of iCKB is well defined. The only difference is the incentive mechanism: oversized receipts are subject to a 10% fee on the amount exceeding a standard deposit.

In the second deposit phase, these rules must be followed:

- The iCKB value of a receipt is calculated as

```pseudocode
iCKB_value(unoccupied_capacity, AR_m) {
    let s = unoccupied_capacity * AR_0 / AR_m;
    if s > standard_deposit_size {
        s = s - (s - standard_deposit_size) / 10
    }
    return s;
}

receipt_iCKB_value(deposit_quantity, deposit_amount, AR_m) {
    return deposit_quantity * iCKB_value(deposit_amount, AR_m);
}
```

- The total iCKB value of input tokens and input receipts must be equal to the total iCKB value of output tokens.
- iCKB xUDT flags are set to `0x80000000` to enable [xUDT owner mode by input type](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0052-extensible-udt/0052-extensible-udt.md#owner-mode-update). This flag must later on be encoded as a `Uint32` Little Endian, so its final encoding is `0x00000080`.
- HeaderDeps must include the hash of the header of the on-chain block containing the receipt transaction for each receipt being converted into iCKB xUDT.
- CellDeps must contain the [iCKB Dep Group](#non-upgradable-deployment).

**Deposit phase 2 example:**

```yaml
CellDeps:
    - iCKB Dep Group cell
    - ...
HeaderDeps:
    - Receipt Block Header Hash
    - ...
Inputs:
    - Receipt:
        Data: ReceiptData
        Type:
            CodeHash: iCKB Logic Hash
            HashType: Data1
            Args: Empty
        Lock: A lock that identifies the user
    - ...
Outputs:
    - Token:
        Data: amount (16 bytes)
        Type:
            CodeHash: Standard xUDT Script
            HashType: Data1
            Args: [iCKB Logic Script Hash, 0x00000080]
        Lock: A lock that identifies the user
```

## Withdrawal

In the Nervos DAO, time is slotted in batches of 180 epochs that start at the deposit. Withdrawal takes two steps:

1. In the first transaction the user requests the withdrawal.
2. In the second transaction the user withdraws the deposit plus compensation. This must be after the end of the 180-epoch batch in which the first transaction happened.

As the [Calculation section of the Nervos DAO RFC](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0023-dao-deposit-withdraw/0023-dao-deposit-withdraw.md#calculation) shows, the withdrawn CKB amount depends on the deposit block and on the withdrawal request block.

iCKB instead unwraps iCKB tokens into Nervos DAO withdrawal cells:

1. In the first transaction the user:
    - Requests the withdrawal from some protocol-controlled deposits.
    - For that quantity, burns the exact corresponding amount of iCKB tokens, receipts or both.
2. The second transaction is a Nervos DAO second withdrawal step.

As seen in [iCKB/CKB Exchange Rate Calculation](#ickbckb-exchange-rate-calculation), for each deposit and receipt the equivalent amount of iCKB is well defined. The only difference is the incentive mechanism: requesting the withdrawal from an oversized deposit is incentivized by a 10% discount on the amount exceeding a standard deposit.

An additional current CKB constraint is that Nervos DAO deposit cells and phase 1 withdrawal cells must use lock scripts of the same serialized size. This is enforced at the node level by the [`DaoScriptSizeVerifier`](https://github.com/nervosnetwork/ckb/blob/2592ddf0502cd4adfe886db893cccc866db3c60f/verification/src/transaction_verifier.rs#L865-L982), which was added as a temporary mitigation for the Nervos DAO occupied-capacity vulnerability. The public [Meepo hardfork note](https://blog.cryptape.com/ckb-vm-changes-under-the-meepo-hardfork#heading-fix-nervos-dao-occupied-capacity-vulnerability) describes the same fix and credits [phroi](https://github.com/phroi) with identifying and reporting the issue. Since iCKB deposits use the empty-args `iCKB Logic` lock, the withdrawal request lock must also have empty args, so ordinary user locks cannot hold it. For this reason, [Owned Owner Script](#owned-owner-script) wraps a DAO withdrawal request together with a user-owned controller cell.

Summing up, when withdrawing, these rules must be followed:

- The iCKB value of receipts is calculated as in [Deposit Phase 2](#deposit-phase-2). The iCKB value of deposits is calculated as


```pseudocode
deposit_iCKB_value(capacity, occupied_capacity, AR_m) {
    return iCKB_value(capacity - occupied_capacity, AR_m);
}
```

- The total iCKB value of input tokens and input receipts must be equal to the total iCKB value of output tokens and input deposits being withdrawn.
- The Withdrawal Request lock must have the same serialized size as the consumed deposit lock under the current CKB node-level DAO rule.
- No more than 64 output cells are allowed under the [currently deployed Nervos DAO script](https://github.com/nervosnetwork/ckb-system-scripts/blob/814eb82c44f560dbdad2be97eb85464062920237/c/dao.c#L565-L591).
- HeaderDeps must include the hash of the header of the on-chain block containing the deposits for each deposit being used to withdraw and each receipt being directly cashed out.
- CellDeps must contain the [iCKB Dep Group](#non-upgradable-deployment).

The [Owned Owner Script](#owned-owner-script) section shows an example of withdrawal phase 1.

One transaction can mix actions from different iCKB phases, for example:

1. Create some new iCKB Deposits and their Receipt.
2. Transform another Receipt into the xUDT iCKB token.
3. Use the xUDT iCKB token to withdraw from some iCKB Deposits.

## Ancillary Scripts

The iCKB protocol would be difficult to use without additional scripts. The following L1 scripts address the needs of iCKB users.

These scripts assume user locks that sign the whole transaction. Locks that delegate signatures, such as `OTX`-style locks, would need extra care. For example, assume that:

- The user lock is OTX-signature-based.
- The user unlocks some cells with a signature in the first OTX transaction.

An attacker could do the following:

- The attacker includes all other cells locked with the delegated user signature in a second OTX.
- The attacker packs this second OTX together with the first OTX in the same transaction.
- These second cells unlock through delegated signature validation.
- The attacker gains control of this second group of cells.

So these scripts use a similar but safer pattern:

- A single transaction mints both a controlled cell and a controller cell.
- In a transaction, there may be multiple controlled cells and controller cells.
- At minting time, one of the cells references the other using the signed relative index distance between them.
- The controlled cell satisfies specific user needs.
- The controlled cell uses the new script as lock.
- The controlled cell may have an updating method using the new script logic.
- The controller cell has ownership of the controlled cell.
- The controller cell uses the new script as type.
- The controller cell has a lock that identifies the user.
- Melting both cells in the same transaction is the only way to consume both cells.

## Owned Owner Script

Ordinary user locks cannot hold an iCKB withdrawal request, so the Owned Owner Script pairs DAO withdrawal requests, iCKB ones included, with owner cells. A transaction may hold multiple owned cells and owner cells. The lifecycle of this script has two transactions: Mint and Melt.

**Owner data molecule encoding:**

```molecule
array Int32            [byte; 4];

struct OwnedOwnerData {
    owned_distance:    Int32,
}
```

### Mint Owned Owner

In the Mint transaction, the output contains:

1. The owned cell, a DAO withdrawal request with this script as lock.
2. The owner cell with this script as type and a lock that identifies the user. This cell stores in its data the signed relative index distance between the owned cell and itself as a signed 32-bit integer encoded in little-endian.

Validation rule: `owned_index == owner_index + owned_distance`

**Withdrawal phase 1 example:**

```yaml
CellDeps:
    - iCKB Dep Group cell
    - ...
HeaderDeps:
    - Deposit Block Header Hash
    - ...
Inputs:
    - Nervos DAO deposit cell with iCKB Logic Script:
        Data: 8 bytes filled with zeros
        Type: Nervos DAO
        Lock:
            CodeHash: iCKB Logic Hash
            HashType: Data1
            Args: Empty
    - Token:
        Data: amount (16 bytes)
        Type:
            CodeHash: Standard xUDT Script
            HashType: Data1
            Args: [iCKB Logic Script Hash, 0x00000080]
        Lock: A lock that identifies the user
    - ...
Outputs:
    - Nervos DAO phase 1 withdrawal cell:
        Data: Deposit cell's inclusion block number
        Type: Nervos DAO
        Lock: Owned role
            CodeHash: Owned Owner Hash
            HashType: Data1
            Args: Empty
    - Owner cell:
        Data: Signed distance from Owned cell (4 bytes)
        Type: Owner role
            CodeHash: Owned Owner Hash
            HashType: Data1
            Args: Empty
        Lock: A lock that identifies the user
    - ...
```

### Melt Owned Owner

In the Melt transaction, the input contains both the owned cell and the owner cell, paired by the same distance rule. If one of the two is missing, the script fails validation.

**Withdrawal phase 2 example:**

```yaml
CellDeps:
    - iCKB Dep Group cell
    - ...
HeaderDeps:
    - Deposit Block Header Hash
    - Withdrawal Request Block Header Hash
    - ...
Inputs:
    - Nervos DAO phase 1 withdrawal cell:
        Data: Deposit cell's inclusion block number
        Type: Nervos DAO
        Lock: Owned role
            CodeHash: Owned Owner Hash
            HashType: Data1
            Args: Empty
    - Owner cell:
        Data: Signed distance from Owned cell (4 bytes)
        Type: Owner role
            CodeHash: Owned Owner Hash
            HashType: Data1
            Args: Empty
        Lock: A lock that identifies the user
    - ...
Outputs:
    - ...
```

## Limit Order Script

Interacting directly with the iCKB protocol has some limitations:

- In transactions containing Nervos DAO script, no more than 64 output cells are allowed under the [currently deployed Nervos DAO script](https://github.com/nervosnetwork/ckb-system-scripts/blob/814eb82c44f560dbdad2be97eb85464062920237/c/dao.c#L565-L591).
- iCKB Logic discourages deposits bigger or smaller than the standard deposit size.
- There may be a mismatch between the amount the user wants to withdraw and the deposits available in the iCKB pool.
- The Nervos DAO does not allow partial withdrawals from a deposit.
- There is no easy way to merge multiple user intentions within a single deposit or withdrawal.

The Limit Order Script abstracts over these limitations. It implements limit orders that anyone can match partially or completely, similar to an ACP lock. It aims to be compatible with all types that follow the sUDT convention:

- Store the amount in the first 16 bytes of cell data.
- Store no data in the witness.

Today these are sUDT and xUDT without extension data. A UDT that stores data in the witness should not be used with the Limit Order Script. A transaction may hold multiple order cells. The lifecycle of this script has three kinds of transactions: Mint, Match and Melt.

**Order data molecule encoding:**

```molecule
array Uint8            [byte; 1];
array Uint32           [byte; 4];
array Uint64           [byte; 8];

array Int32            [byte; 4];
array Byte32           [byte; 32];

struct OutPoint {
    tx_hash:           Byte32,
    index:             Uint32,
}

struct Ratio {
    ckb_multiplier:    Uint64,
    udt_multiplier:    Uint64,
}

struct OrderInfo {
    ckb_to_udt:        Ratio,
    udt_to_ckb:        Ratio,
    ckb_min_match_log: Uint8,
}

struct MintOrderData {
    padding:           Byte32,
    master_distance:   Int32,
    order_info:        OrderInfo,
}

struct MatchOrderData {
    master_outpoint:   OutPoint,
    order_info:        OrderInfo,
}

union OrderData {
    MintOrderData,
    MatchOrderData,
}
```

### Mint Limit Order

In Mint transactions, the output contains:

1. The limit order cell itself with a UDT as type and this script as lock. In the cell data field, this lock stores the following information:
    - `padding` is used to achieve the same `OrderData` length for both variants.
    - `master_distance` expresses the signed relative index distance between this cell and the master cell.
    - `ckb_to_udt` expresses the order exchange ratio from CKB to UDT.
    - `udt_to_ckb` expresses the order exchange ratio from UDT to CKB.
    - A ratio with both multipliers at zero disables that direction. At least one ratio must be enabled. When both are, converting back and forth must not lose value.
    - `ckb_min_match_log` expresses the logarithm in base 2 of the minimum partial match of the exchanged asset. The UDT minimum match is calculated using the `udt_to_ckb` ratio.

2. The master cell with this script as type and a lock that identifies the user. This cell controls the limit order cell.

Validation rules:

- Only the `MintOrderData` variant of `OrderData` is allowed for a newly minted order.
- `padding` must be all zeros.
- Minted order output `index` plus `MintOrderData.master_distance` must be equal to its master cell output `index`.

- `ckb_min_match_log` valid values are from 0 to 64, inclusive.
- Additional cell data is not allowed in order cells.

**Mint example:**

```yaml
CellDeps:
    - iCKB Dep Group cell
    - ...
Inputs:
    - ...
Outputs:
    - Limit Order cell:
        Data:
            - Amount (16 bytes),
            - MintOrderData variant of OrderData
        Type: xUDT
        Lock: Limit Order role
            CodeHash: Limit Order Hash
            HashType: Data1
            Args: Empty
    - Master cell:
        Data: ...
        Type: Master role
            CodeHash: Limit Order Hash
            HashType: Data1
            Args: Empty
        Lock: A lock that identifies the user
```

### Match Limit Order

In Match transactions, the allowed input limit order `OrderData` variants are `MintOrderData` and `MatchOrderData`. The only allowed output variant is `MatchOrderData`.

The only difference between `MintOrderData` and `MatchOrderData` is that `master_outpoint` replaces `padding` and `master_distance`, keeping track of the original master outpoint of the matched order.

Validation rules:

- The order must give away exactly one asset, in a direction one of its enabled ratios allows, using the multipliers of that ratio:
    - `in_ckb * ckb_multiplier + in_udt * udt_multiplier <= out_ckb * ckb_multiplier + out_udt * udt_multiplier`
- A match must be at least the minimum match, measured on the asset the order gives away:
    - CKB to UDT: `in_ckb >= out_ckb + 2^ckb_min_match_log`
    - UDT to CKB, using the `udt_to_ckb` ratio: `in_udt * udt_multiplier >= out_udt * udt_multiplier + 2^ckb_min_match_log * ckb_multiplier`
    - A match that completely fulfills the order is exempt.
- An order already completely fulfilled cannot be matched.
- Only the `MatchOrderData` variant of `OrderData` is allowed as the matched order output.
- The implicit Master outpoint must be equal between the input and its matched output order:
    1. If input `OrderData` is the variant `MintOrderData`, then input order `outpoint.tx_hash` must be equal to its matched output order `master_outpoint.tx_hash`. Additionally, input order `outpoint.index + master_distance` must be equal to its matched output order `master_outpoint.index`.
    2. If input `OrderData` is the variant `MatchOrderData`, then `master_outpoint` must be equal between input and its matched output order.
- The UDT type, `ckb_to_udt`, `udt_to_ckb` and `ckb_min_match_log` must be equal between input and its matched output order.
- Additional cell data is not allowed in order cells.

**Match example:**

```yaml
CellDeps:
    - iCKB Dep Group cell
    - ...
Inputs:
    - Limit Order cell:
        Data:
            - Amount (16 bytes),
            - MintOrderData variant of OrderData
        Type: xUDT
        Lock: Limit Order role
            CodeHash: Limit Order Hash
            HashType: Data1
            Args: Empty
Outputs:
    - Limit Order cell:
        Data:
            - Amount (16 bytes),
            - MatchOrderData variant of OrderData
        Type: xUDT
        Lock: Limit Order role
            CodeHash: Limit Order Hash
            HashType: Data1
            Args: Empty
```

### Melt Limit Order

In the Melt transaction, the input contains both the order cell and its master cell. If one of the two is missing, the script fails validation. Any limit `OrderData` variant is allowed as input.

Validation rules:

- The implicit Master outpoint must be equal between the input order cell and its input master cell:
    1. If the order `OrderData` is the variant `MintOrderData`, then the order `outpoint.tx_hash` must be equal to the input master `outpoint.tx_hash`. Additionally, the order `outpoint.index + master_distance` must be equal to the master `outpoint.index`.
    2. If the order `OrderData` is the variant `MatchOrderData`, then the order `master_outpoint` must be equal to the master `outpoint`.

**Melt example:**

```yaml
CellDeps:
    - iCKB Dep Group cell
    - ...
Inputs:
    - Limit Order cell:
        Data:
            - Amount (16 bytes),
            - MatchOrderData variant of OrderData
        Type: xUDT
        Lock: Limit Order role
            CodeHash: Limit Order Hash
            HashType: Data1
            Args: Empty
    - Master cell:
        Data: ...
        Type: Master role
            CodeHash: Limit Order Hash
            HashType: Data1
            Args: Empty
        Lock: A lock that identifies the user
Outputs:
    - ...
```

One transaction can mix actions from different Limit Order phases, for example:

1. Mint many new Limit Orders.
2. Match many existing Limit Orders.
3. Melt many old Limit Orders.

## Exit Under Low Liquidity

Deposits, withdrawals and limit orders compose into an exit flow for low-liquidity cases. A user should first withdraw the best available combination of whole deposits, then only consider a lossy action for the remaining iCKB:

- **Whole-deposit withdrawal:** withdraw the available deposit combination with the greatest total iCKB value that does not exceed the balance of the user. In other words, choose deposits where `sum(deposit_iCKB_value) <= iCKB_balance` and maximize `sum(deposit_iCKB_value)`.
- **Limit-order fallback:** if no whole-deposit combination exactly matches the balance of the user, offer the remaining iCKB as a limit order from iCKB to CKB. That order lets another participant satisfy the mismatch without creating a non-standard deposit.
- **Receipt top-up:** if the order stays unmatched and the minimum and maximum deposit sizes permit it, a user or matcher creates one or more non-standard deposits. After the deposit block header is available, those receipts have exact iCKB values. A withdrawal can then consume the remaining iCKB and receipts together to request withdrawal from an available deposit.

For example, assume only standard `100,000 iCKB` deposits are available and a user holds `170,000 iCKB`:

1. The user withdraws one `100,000 iCKB` deposit first, leaving `70,000 iCKB`.
2. The user leaves the `70,000 iCKB` remainder as a limit order from iCKB to CKB.
3. If no matcher takes that order, the user cancels it and creates a non-standard deposit intended to produce a receipt worth slightly more than `30,000 iCKB`.
4. After inclusion, the user combines the remaining `70,000 iCKB` and `30,000 iCKB` from that receipt to request withdrawal from another `100,000 iCKB` deposit.

The `30,000 iCKB` receipt share represents CKB the user has just added to the pool. The recovered value is the old `70,000 iCKB`. The `82 CKB` of occupied capacity of the new deposit stays with it for whoever withdraws it later, while the user receives the `82 CKB` of the standard deposit they withdraw, so the two cancel out.

The user targets slightly above `30,000 iCKB` because the receipt value depends on the deposit block header. Since withdrawals must balance exactly, the excess ends up in a small iCKB cell that can be burned in a separate xUDT-only transaction to reclaim its occupied capacity.

This path is a last resort: the user must provide the CKB for the new deposit upfront and gets it back only when the second withdrawal completes, on top of extra transactions and fees.

## Unsigned Lock Witnesses Malleability

All the scripts presented in this whitepaper (iCKB Logic Script, Owned Owner Script and Limit Order Script) follow a novel pattern: a script is the lock of one cell and the type of another. The pattern allows great flexibility, but it has an implicit weakness. The cell that uses the script as lock does not rely on signature-based verification. So an attacker can change the witnesses in the same group (lock, input type and output type) after the user signs. [Credits to @XuJiandong for the discovery](https://github.com/ickb/whitepaper/issues/22).

**Rule of thumb:** if a script in a transaction needs to store data in the witness and this data can be tampered with without making the transaction invalid, then this transaction must not use the scripts of this whitepaper.

This witness malleability does not affect the current iCKB use cases, because no freely tamperable data is ever stored in witnesses.

## Confusion Attack on Limit Order

Nervos L1 does not execute output locks during validation. So an attacker may create a limit order that shares the master cell of an existing limit order. This can confuse front-end code that looks for the correct order. Users must take care when melting their limit order and master cell: picking the wrong order could lock the funds of their original order forever. More details in the [dedicated GitHub issue](https://github.com/ickb/whitepaper/issues/19).

The most practical solution is to fetch the original Mint transaction of the Limit Order (LO). With it, it's possible to validate (on the front-end) that all the LO parameters are the same between the current LO and the initial Mint LO, but if there are still multiple LOs for the same Master Cell, an additional heuristic is required.

### Directional LO Heuristic

Directional LOs do not increase in value. Usually they stay constant throughout their life cycle. They only increase in value when whoever matches them makes a mistake. Normally, once certain progress is reached (for example, the LO has been 50% matched), it is not reversible.

**Qualifications for Directional LO:**

- LO has the same parameters as Mint LO
- LO has at least the same value as Mint LO
- LO has at least the same progress as Mint LO

**Heuristic:** if there are multiple LOs with the same Master cell, choose the LO with the **best progress**.

**Counterintuitive property:** a 100% matched LO (with value equal to Mint) is preferred over a 0% matched LO (with possibly greater value, but very likely forged by an attacker).

### Dual-Sided LO Heuristic

Dual-Sided LOs (those with two ratios) can increase in value. They increase in value when whoever matches them goes back and forth between the two assets. So there is no concept of progress here. Any distribution of assets in the LO is not final and can be altered at any time.

**Qualifications for Dual-Sided LO:**

- LO has the same parameters as Mint LO
- LO has at least the same value as Mint LO

**Heuristic:** if there are multiple LOs with the same Master cell, choose the LO with the **best value**.

### Implementation

The SDK of the iCKB stack (`@ickb/sdk`) applies the Directional LO Heuristic when it reads orders, grouping live orders by their Master cell:

1. Fetch the original Mint LO for a given Master cell and treat it as the origin.
2. Reject any candidate LO whose lock script, UDT type, resolved Master outpoint, or order parameters differ from the origin, or whose normalized value is lower than the origin. Here `normalized value` means the order value computed from unoccupied CKB and UDT with the order multipliers:
   - CKB -> UDT: `ckb_unoccupied * ckb_to_udt.ckb_multiplier + udt_value * ckb_to_udt.udt_multiplier`
   - UDT -> CKB: `ckb_unoccupied * udt_to_ckb.ckb_multiplier + udt_value * udt_to_ckb.udt_multiplier`
3. Also reject any candidate whose progress is lower than the origin. Here `progress` means the amount already converted into the target asset, so it is monotonic and favors the real matched lineage over a larger but still unprogressed forgery:
   - CKB -> UDT: `progress = udt_value * ckb_to_udt.udt_multiplier`
   - UDT -> CKB: `progress = ckb_unoccupied * udt_to_ckb.ckb_multiplier`
4. Choose the candidate with the best progress. Among equals, prefer the greater normalized value, then a newly minted LO over a non-mint LO. If candidates still tie, skip the group: never choose by indexer order.

The stack currently neither places nor handles Dual-Sided LOs: it does not match, estimate, display or melt them.

This is still a client-side heuristic for immutable deployed behavior, not an on-chain proof that forged higher-progress descendants cannot exist. Consumers should use the resolved order groups from `@ickb/sdk` instead of pairing order and master cells by hand.

## Audit

This whitepaper and the [iCKB Scripts code](https://github.com/ickb/contracts/tree/master/scripts) have been reviewed internally by developers experienced in Nervos L1. [Scalebit](https://scalebit.xyz/reports/20240911-ICKB-Final-Audit-Report.pdf) audited the scripts externally.

A later executable review of the deployed release binaries, begun on 2026-05-01 and updated as the protocol tests evolve, is available in the iCKB contracts repository as [`ICKB-Audit-Report.md`](https://github.com/ickb/contracts/blob/master/ICKB-Audit-Report.md). That review covers `iCKB Logic`, `Owned Owner`, `Limit Order` and the shared `utils` crate.

## Non-Upgradable Deployment

iCKB has been built in the open as a public good from the start, so its scripts are deployed in a non-upgradable way. Concretely, the deployed script references below use `hash_type = data1`: the scripts load code from `cell_deps` by exact cell data hash, so validation is pinned to the deployed binary bytes. By contrast, `hash_type = type` loads code by type-script hash, so the referenced code cell can be replaced by another cell with the same type script and different contents, with the replacement policy then governed by the lock script of that code cell. This `data1` reference mode is what makes the live deployment non-upgradable.

As a separate deployment detail, the published binary cells themselves are locked with a `secp256k1_blake160` zero lock, an unspendable lock. This does not make the live script references upgradable, because under `data1` the protocol points to the deployed bytes directly. It only means no trusted operator key stays embedded as an owner of the binary cells.

Additionally, the protocol uses the following dependency group:

- iCKB Logic
- Limit Order
- Owned Owner
- xUDT
- Secp256k1 Blake160
- Nervos DAO
- Secp256k1 Data
- Secp256k1 Blake160 Multisig

### [Mainnet Deployment](https://explorer.nervos.org/transaction/0xd7309191381f5a8a2904b8a79958a9be2752dbba6871fa193dab6aeb29dc8f44)

#### [iCKB Logic Mainnet Deployment](https://explorer.nervos.org/script/0x2a8100ab5990fa055ab1b50891702e1e895c7bd1df6322cd725c1a6115873bd3/data1)

| parameter | value |
| --- | --- |
| code_hash | 0x2a8100ab5990fa055ab1b50891702e1e895c7bd1df6322cd725c1a6115873bd3 |
| hash_type | data1 |
| tx_hash | 0x621a6f38de3b9f453016780edac3b26bfcbfa3e2ecb47c2da275471a5d3ed165 |
| index | 0x0 |
| dep_type | depGroup |

#### [Limit Order Mainnet Deployment](https://explorer.nervos.org/script/0x49dfb6afee5cc8ac4225aeea8cb8928b150caf3cd92fea33750683c74b13254a/data1)

| parameter | value |
| --- | --- |
| code_hash | 0x49dfb6afee5cc8ac4225aeea8cb8928b150caf3cd92fea33750683c74b13254a |
| hash_type | data1 |
| tx_hash | 0x621a6f38de3b9f453016780edac3b26bfcbfa3e2ecb47c2da275471a5d3ed165 |
| index | 0x0 |
| dep_type | depGroup |

#### [Owned Owner Mainnet Deployment](https://explorer.nervos.org/script/0xacc79e07d107831feef4c70c9e683dac5644d5993b9cb106dca6e74baa381bd0/data1)

| parameter | value |
| --- | --- |
| code_hash | 0xacc79e07d107831feef4c70c9e683dac5644d5993b9cb106dca6e74baa381bd0 |
| hash_type | data1 |
| tx_hash | 0x621a6f38de3b9f453016780edac3b26bfcbfa3e2ecb47c2da275471a5d3ed165 |
| index | 0x0 |
| dep_type | depGroup |

#### iCKB xUDT Mainnet

| parameter | value |
| --- | --- |
| name | iCKB |
| symbol | iCKB |
| decimals | 8 |
| metadata_tx_hash | 0x490cd47d7491b8dcb74f22bd7607b176bf7dbe13d4cc9c2d0f50dc7208082f6d |
| script_hash | 0xd485c2271949c232e3f5d46128336c716f90bcbf3cb278696083689fbbcd407a |
| code_hash | 0x50bd8d6680b8b9cf98b73f3c08faf8b2a21914311954118ad6609be6e78a1b95 |
| hash_type | data1 |
| args | 0xb73b6ab39d79390c6de90a09c96b290c331baf1798ed6f97aed02590929734e800000080 |
| tx_hash | 0x621a6f38de3b9f453016780edac3b26bfcbfa3e2ecb47c2da275471a5d3ed165 |
| index | 0x0 |
| dep_type | depGroup |

### [Testnet Deployment](https://pudge.explorer.nervos.org/transaction/0x9ac989b3355764f76cdce02c69dedb819fdfbcbda49a7db1a2c9facdfdb9a7fe)

#### [iCKB Logic Testnet Deployment](https://pudge.explorer.nervos.org/script/0x2a8100ab5990fa055ab1b50891702e1e895c7bd1df6322cd725c1a6115873bd3/data1)

| parameter | value |
| --- | --- |
| code_hash | 0x2a8100ab5990fa055ab1b50891702e1e895c7bd1df6322cd725c1a6115873bd3 |
| hash_type | data1 |
| tx_hash | 0xf7ece4fb33d8378344cab11fcd6a4c6f382fd4207ac921cf5821f30712dcd311 |
| index | 0x0 |
| dep_type | depGroup |

#### [Limit Order Testnet Deployment](https://pudge.explorer.nervos.org/script/0x49dfb6afee5cc8ac4225aeea8cb8928b150caf3cd92fea33750683c74b13254a/data1)

| parameter | value |
| --- | --- |
| code_hash | 0x49dfb6afee5cc8ac4225aeea8cb8928b150caf3cd92fea33750683c74b13254a |
| hash_type | data1 |
| tx_hash | 0xf7ece4fb33d8378344cab11fcd6a4c6f382fd4207ac921cf5821f30712dcd311 |
| index | 0x0 |
| dep_type | depGroup |

#### [Owned Owner Testnet Deployment](https://pudge.explorer.nervos.org/script/0xacc79e07d107831feef4c70c9e683dac5644d5993b9cb106dca6e74baa381bd0/data1)

| parameter | value |
| --- | --- |
| code_hash | 0xacc79e07d107831feef4c70c9e683dac5644d5993b9cb106dca6e74baa381bd0 |
| hash_type | data1 |
| tx_hash | 0xf7ece4fb33d8378344cab11fcd6a4c6f382fd4207ac921cf5821f30712dcd311 |
| index | 0x0 |
| dep_type | depGroup |

#### iCKB xUDT Testnet

| parameter | value |
| --- | --- |
| name | iCKB |
| symbol | iCKB |
| decimals | 8 |
| metadata_tx_hash | 0x8b33577d05662003f206fb2886c32810866dca51821f0db31e3a05b06a7e3bf9 |
| script_hash | 0xd485c2271949c232e3f5d46128336c716f90bcbf3cb278696083689fbbcd407a |
| code_hash | 0x50bd8d6680b8b9cf98b73f3c08faf8b2a21914311954118ad6609be6e78a1b95 |
| hash_type | data1 |
| args | 0xb73b6ab39d79390c6de90a09c96b290c331baf1798ed6f97aed02590929734e800000080 |
| tx_hash | 0xf7ece4fb33d8378344cab11fcd6a4c6f382fd4207ac921cf5821f30712dcd311 |
| index | 0x0 |
| dep_type | depGroup |

## Useful Resources

- [iCKB DApp](https://ickb.org)
- [Hashing it Out introduction to iCKB](https://www.youtube.com/watch?v=CcFFuenup38&t=781s)
- [iCKB Thread on Telegram](https://t.me/NervosNation/307406)
- [\[AMA\] Everything iCKB on Nervos Talk](https://talk.nervos.org/t/ama-everything-ickb/7871)
- [Thread for iCKB development on Discord](https://discord.com/channels/657799690070523914/980237827122032730)
- [iCKB AMA on Reddit](https://old.reddit.com/r/NervosNetwork/comments/1erw6v8/ickb_ama/)
- [iCKB journey into CoBuild on Nervos Talk](https://talk.nervos.org/t/ickb-journey-into-cobuild/7918)
- [iCKB Scripts code](https://github.com/ickb/contracts/tree/master/scripts)
- [Scalebit Audit](https://scalebit.xyz/reports/20240911-ICKB-Final-Audit-Report.pdf)
- [Initial proposal on Nervos Talk](https://talk.nervos.org/t/looking-for-feedback-ickb-a-tokenization-of-nervosdao-deposits/6772)


## License

This whitepaper is distributed under [MIT License](https://github.com/ickb/whitepaper/blob/master/LICENSE.txt).
