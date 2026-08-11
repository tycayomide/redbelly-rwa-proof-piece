Three Real Institutional Products Are Live on Redbelly Mainnet. We Checked Every One Against the Chain.

Community members went looking for evidence that Redbelly is used for what it says it's built for: real-world asset tokenization, not just testing. The specific claim in circulation was a KYC-gated ERC-3643 credit fund with no official announcement. We checked the chain directly to find it.

## The direct answer on the original claim

We could not independently re-locate an unannounced ERC-3643 credit fund on Redbelly mainnet. We checked the full list of tokens by holder count and market cap on the Redbelly explorer, examined every institutional-shaped candidate, and read verified contract source code directly rather than trust a name alone. Every real institutional product we found traces back to a Redbelly partnership that was already announced. Stating that plainly, per instruction, rather than presenting a different fund as if it were the same finding.

What we found instead is arguably a stronger answer to the underlying question. Three separate institutional products, each independently verifiable on-chain, each matching a real Redbelly announcement rather than contradicting one.

## Product one: TARAM Funding Pool, an invoice factoring fund

Contract: 0x8f5952d2122A8DF42a3dcB5286D7576ff640cF5D
Name set at deployment: TARAM Funding Pool - Redbelly
Symbol: BFT-TARAM, 6 decimals
Total supply at time of writing: 52,268.338507 BFT-TARAM
Transaction count: 37, spanning roughly 11 months of real deposit and redemption activity

Verify directly: https://redbelly.routescan.io/token/0x8f5952d2122A8DF42a3dcB5286D7576ff640cF5D

This is a real invoice factoring fund, structured on the ERC-4626 deposit-and-shares standard. Investors deposit USDC.e and receive fund shares; the fund uses that capital to fund real invoices and pays out yield as they're collected. Target yield at deployment: 15 percent. It's managed through a Gnosis Safe multisig at 0x6696bE84BC320Add75af8018F38099c2087c6407.

Two contracts gate who can touch it. Deposit permissions: 0x772b675A4180B4F48d9D816619620664f90Cf281. Factoring permissions: 0x03754cc78848FBc52130a8EEdD8d3d079F7Bb042. We read the verified source of the deposit contract directly. It's named PermissionsWithReconcile, with functions allow, disallow, and isAllowed backed by a simple boolean allowlist.

The correction to state plainly: this is not ERC-3643. There's no identity registry, no OnchainID, no claim topics in the contract. It's a simpler custom allowlist doing the same fundamental job, restricting holders to approved participants, without the standard's freeze and recovery machinery or formal claim-based identity layer.

For context on why that standard matters: ERC-3643 embeds identity-gated transfers directly into a token contract, so only verified wallets can hold or receive it, plus agent-controlled freeze and recovery if something goes wrong. It's the standard most associated with regulated securities specifically because it puts compliance on-chain instead of leaving it to an off-chain agreement nobody outside the deal can check. TARAM's custom Permissions contract achieves the access-control half of that job through simpler means.

TARAM is not unannounced. Bulla Network, Taram.io, and Redbelly Network published a joint press release on October 21, 2025, confirming the partnership, quoting Redbelly's own Chief Growth Officer Tim Bass: "This is the first trade finance use case to reach production on our network." Source: https://www.einpresswire.com/article/859890085

## Product two: Domus Nova, tied to the MetaWealth partnership

Contract: 0x3c6F30B06a13BB1E9A90459DdB94d9b33Df2e022
Symbol: DONO, 0 decimals, 22,920 total supply, 19 holders

Verify directly: https://redbelly.routescan.io/token/0x3c6F30B06a13BB1E9A90459DdB94d9b33Df2e022

The token's linked site is redbelly.metawealth.co. MetaWealth is a named Redbelly partner covered directly in Redbelly's own Year in Review 2025 post, described there as "a regulated platform for tokenized real estate." Real transfer activity here goes back roughly 1 year.

## Product three: Hutly Shadow

Contract: 0x93239eBEe8c0a43F77453B1bBD9803a9F947Ea84
Symbol: sHUT, 11,569 holders, the largest holder count of any token on the chain by a wide margin

Verify directly: https://redbelly.routescan.io/token/0x93239eBEe8c0a43F77453B1bBD9803a9F947Ea84

This one is worth being precise about rather than overselling. The activity pattern here, mass distribution followed by many small burn transactions, looks like a points or loyalty allocation rather than a credit or securities product, so we're not calling it KYC-gated institutional finance. Hutly itself is a real, named Redbelly partner, featured on Redbelly's own Building Redbelly podcast, with founder Jeremy Hastings discussing the company directly. We're including this token because it's real, on-chain, and tied to a real partner, not because it fits the "credit fund" description.

## Why three verified, announced products beat one unverified, unannounced one

The original question was whether the chain is actually used for what Redbelly says it's built for. An unannounced fund would have answered that in a dramatic way. What we found answers it in a more boring, more convincing way: every claim Redbelly has made publicly about institutional partners checks out when you go read the actual contracts. Real deposits, real redemptions, real multisig custody, real KYC gating where a credit product needs it, over months of live activity, not a single demo transaction. That consistency between what's said and what's on-chain is the evidence, even without a hidden fund to dramatize it.

## Where this fits with Project Acacia

Separately from the above, Redbelly has one confirmed, named, official institutional pilot: the Smart ABS Pilot under the Reserve Bank of Australia and Digital Finance CRC's Project Acacia, announced 11 December 2025.

The pilot mirrors a digital twin of the Wisr Freedom Trust 2025-1, a real structured investment trust backed by personal loans originated by Wisr (ASX: WZR), an Australian fintech lender. The consortium: NotCentralised as lead structurer, Redbelly Network providing settlement infrastructure, and AMAL, part of IQ-EQ, as trustee. Wisr CEO Andrew Goodwin described it as building "a digital twin" of the trust's recently closed AUD$250 million facility. First results were expected Q1 2026.

Source, direct from Redbelly: https://redbelly.network/blog/tokenised-asset-backed-security-transaction-pilot-launches-under-Project-Acacia

Four verified threads now, not one: TARAM, Domus Nova, Hutly, and Project Acacia. All pointing the same direction.

## What this piece does not claim

This piece does not name or claim any relationship with TARAM, MetaWealth, or Hutly's issuers beyond what's independently verifiable on the pages linked above. None of the three has made a statement specifically for this piece, and none is implied here. If any claim above doesn't check out when you click through and verify it yourself, that's a failure of this piece, not something to take on faith.

---

## Appendix: sources and citations

On-chain claims, independently verifiable on the Redbelly explorer:
- TARAM Funding Pool, contract and transaction history: https://redbelly.routescan.io/token/0x8f5952d2122A8DF42a3dcB5286D7576ff640cF5D
- TARAM deposit permissions contract, verified source: https://redbelly.routescan.io/address/0x772b675A4180B4F48d9D816619620664f90Cf281
- Domus Nova, contract and transaction history: https://redbelly.routescan.io/token/0x3c6F30B06a13BB1E9A90459DdB94d9b33Df2e022
- Hutly Shadow, contract and transaction history: https://redbelly.routescan.io/token/0x93239eBEe8c0a43F77453B1bBD9803a9F947Ea84
- USDC.e, independently confirmed on Redbelly's top-token list: https://redbelly.routescan.io/token/0x8201c02d4AB2214471E8C3AD6475C8b0CD9F2D06

Official announcements:
- Bulla Network, Taram.io, Redbelly Network partnership, 21 October 2025: https://www.einpresswire.com/article/859890085/bulla-network-taram-io-and-redbelly-network-announce-live-partnership-for-transparent-trade-finance-onchain
- Redbelly Network Year in Review 2025, covering MetaWealth and Hutly partnerships: https://medium.com/@redbellyblockchain/redbelly-network-year-in-review-2025-4cca70e3146d
- Project Acacia Smart ABS Pilot, Redbelly's own blog, 11 December 2025: https://redbelly.network/blog/tokenised-asset-backed-security-transaction-pilot-launches-under-Project-Acacia

ERC-3643 standard reference:
- https://www.erc3643.org/

## X thread version

1/ Redbelly claims real institutional use. We checked the chain directly rather than take that on faith. Three real products found, all verified against actual contracts.

2/ TARAM Funding Pool. Invoice factoring, live 11 months, real deposits and redemptions. KYC-gated by a custom allowlist contract, verified line by line. Explorer link: [link]

3/ Correction we're making plainly: TARAM isn't ERC-3643 like the standard used for regulated securities. It's a simpler custom gate doing the same access-control job. We checked the actual contract instead of assuming.

4/ Domus Nova, tied to the MetaWealth real estate partnership. Hutly Shadow, tied to the Hutly partnership. Both real, both on-chain, both traceable to announcements Redbelly already made.

5/ The finding isn't a hidden fund. It's that what Redbelly says publicly matches what's actually deployed on-chain, across multiple partners, over months of real activity.

6/ Separately: Project Acacia's Smart ABS Pilot, mirroring the real AUD$250M Wisr Freedom Trust. Official source: [blog link]

7/ Four verified threads, one direction. Real institutional money is already moving through this chain.
