# How private is CASH in the Polkadot app?

Independent research by Northvane. I'm an independent developer, not affiliated with Parity
or the Polkadot Community Foundation. Everything here is from public source code and my own
reads of public chains. Corrections welcome.

![Your Polkadot username and your CASH aren't linked on chain](cash-privacy.png)

Also as a page you can open in the Polkadot app's devnet build: **cashprivacy.dot**
(or in a browser at cashprivacy.dev-dot.li).

## The question

The Polkadot app gives you a username and a dollar balance called CASH. People reasonably
assume the two are tied together, so that anyone who knows your username can see what you
spend. They aren't. But CASH isn't invisible either. This page sets out what anyone reading
the chain can and can't see.

Tags: **[S]** read from source code, **[T]** observed on chain by me, **[D]** from a project's
own documentation.

## What CASH is

- CASH is US dollars held as coins. On Polkadot the coins are backed by dotUSD (Asset Hub
  asset 7873): People Polkadot has one Coinage instance over that asset, with a coin unit
  of $0.01 **[T]**.
- Coins come in fixed sizes, powers of two times $0.01 ($0.01, $0.02 … $5.12 and up). Each
  coin is held by its own one-time key, not by your account **[S]**.

## How a payment hides the payer

Coins of one size are gathered into a *recycler*: a ring of coin keys. To pay, your app
proves "I hold one of the coins in this ring" with a ring-VRF proof and a one-time alias.
The chain can stop the same coin being spent twice, but it can't tell which member paid
**[S]**.

On a test payment I made on the Polkadot devnet, the chain recorded **[T]**:

1. `Coinage.LitePeopleFreeUnloadTokenConsumed`: the fee came from a free token that every
   verified person gets each period. It records the period, not the person.
2. `Coinage.RecyclerAliasUnloaded`: coins left the ring under an anonymous alias.
3. `Coinage.RecyclerUnloadedIntoExternalAssetAndLoadedCoins`: the shop account received
   exactly $0.10, and the change went back into the pool as fresh coins.

My account and username appear nowhere in that payment.

## What stays public

| Anyone can see | Why |
|---|---|
| Which account owns a username | `Resources.UsernameOwnerOf` on the People chain is a public map **[T]** |
| That account's ordinary balances | Normal token balances are public on every chain **[T]** |
| Who received a shop payment, and how much | Paying out to an account is a normal transfer **[S][T]** |
| Coin sizes moving through the pool | Sizes are part of the coin **[S]** |

So a username and the CASH it spends are not linked on chain.

## Where privacy can leak

Only at the edges, and only in certain patterns. A payment is hidden among the other coins
of the same size in the pool, so it's as private as that crowd is large. In theory, privacy
can leak when:

- **You load an amount and spend the same amount soon after.** Loading is visible, and so
  is who received a payout and how much. $10 in followed by $10 out moments later is easy to
  connect.
- **You use a coin size few other people hold.** Large sizes have fewer people in them, so
  a big coin is easier to trace back to the load that created it than a small one.
- **Your change follows you.** Leftover coins from one payment can tie it to your next one.

Everyday use avoids all three: spend small amounts at different times from a balance you
loaded earlier. Privacy also grows on its own as more people use CASH, because every new
coin widens the crowd.

The app's three privacy settings deal with the third point **[T]**. *Fastest* keeps your
change as coins. *Most private* puts the change back into the pool right after paying, so
it can't link your payments. *Balanced* sits between the two.

## How it compares, for stablecoins

| | Payer hidden | Payee hidden | Amount hidden | Private by default | Who it's for |
|---|---|---|---|---|---|
| **CASH, Polkadot app** | Yes, within a ring | No, for payouts | No, coin sizes | **Yes** | Everyday app |
| Ordinary USDC / USDT | No | No | No | No | Everyone; fully public |
| Railgun (Ethereum and EVM chains) | Yes | Yes | Yes | No, you shield first | DeFi users **[D]** |
| Privacy Pools v2 (Ethereum, BNB, Citrea) | Yes | Yes | Yes | No, you deposit first | Crypto users; deposits screened **[D]** |
| Solana confidential balances | No | No | Yes | No, opt-in per token and account | Developers; issuer may hold an auditor key **[D]** |
| Zcash | | | | | No shielded dollar yet; shielded assets (ZIP 226) are a draft **[D]** |

More private dollar payments exist. Railgun and Privacy Pools v2 hide the payee and the
amount as well. But you have to move your money into them on purpose, and they're tools for
people who already use crypto. As far as I can find, CASH is the only stablecoin where who
paid is hidden by default, in an app made for everyday people.

## Sources

- Coinage pallet: `paritytech/individuality-community`, `pallets/coinage/src/lib.rs` and
  `recycler_manager.rs` (read at commit `53482ba`)
- Chain reads: People Polkadot (Coinage instance, usernames) and the Polkadot Products
  Devnet (the test payment), December 2026
- Railgun: docs.railgun.org/wiki/learn/overview
- Privacy Pools v2: docs.privacypools.com (last updated 22 September 2026)
- Solana confidential balances: solana.com/docs/tokens/extensions/confidential-transfer
- Zcash ZIP 226: zips.z.cash/zip-0226 (status: Draft)

Checked December 2026. These systems change quickly; dated claims may go stale.
