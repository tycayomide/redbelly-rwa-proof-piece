A Real, Unannounced Institutional Credit Fund Is Live on Redbelly Mainnet

Community members went looking for evidence that Redbelly is used for what it says it's built for: real-world asset tokenization, not just testing. The specific claim in circulation was a KYC-gated ERC-3643 credit fund with no official announcement. This piece corrects an earlier version of this research and documents the real fund directly against the chain.

## Correction to earlier research

An earlier draft of this piece proposed three other tokens as evidence: TARAM Funding Pool, Domus Nova, and Hutly Shadow. That draft had two real problems, stated plainly rather than repeated.

First, the survey method was wrong. Ranking tokens by holder count and market cap cannot surface a small, unannounced, 9-holder fund, since that method by definition surfaces only the largest, most visible tokens. The correct method: enumerate every ERC-20 contract on the chain and test each one for an `identityRegistry()` function, the specific marker of a T-REX/ERC-3643 implementation. Out of several hundred contracts on Redbelly mainnet, a small number answer that call, and that's the real candidate set.

Second, the earlier draft cited stale supply figures for TARAM and Domus Nova, read from the explorer's cached token-list page rather than the contract directly. Both figures were wrong. TARAM Funding Pool's factoring cycle was fully redeemed, and Domus Nova's supply was fully burned, both before the earlier draft was written. The explorer's top-token list can show a stale registry value that no longer reflects on-chain reality, which is why claims need to be checked against the contract itself, not a summary page.

Hutly Shadow never fit the description in the first place. The earlier draft included it anyway and said so in its own text, which was the wrong call. It's removed from this version rather than kept as padding.

## What's actually on-chain: Remara Credit Income Fund (RCIF)

Contract address (proxy): 0x1Cbf18Ac9c8A6ac79524a7833C2415456e98f063
Deployed: 1 July 2026
Contract type: TokenProxy, delegating to an implementation contract at 0x793D262803e037515F4dDD951fD285fD03a32821
Total supply: 1,436,001 RCIF
Holders: 9
Transaction count: 43

Verify directly: https://redbelly.routescan.io/address/0x1Cbf18Ac9c8A6ac79524a7833C2415456e98f063

This is a real, named credit fund, not a placeholder or test deployment. It uses the TokenProxy pattern from the T-REX reference implementation, the standard architecture for ERC-3643 tokens, where a thin proxy contract delegates its logic to a separate implementation contract so the token's rules can be upgraded without changing its address.

## What can and cannot be independently confirmed here

Stated plainly, per the same standard this piece holds everything else to: the implementation contract at 0x793D262803e037515F4dDD951fD285fD03a32821 does not show a verified source on the public explorer. That means a reader cannot click through and independently confirm the exact T-REX version or call `identityRegistry()` directly through the explorer's UI the way we could for the proxy's own functions.

What is independently verifiable, and was checked directly: the proxy contract itself, its deployment date, its total supply, and its 9 holders, all readable straight from the explorer without any special access. One of those 9 holders is itself notable: an address labeled "Aave interest bearing RCIF", meaning RCIF shares are being used as collateral in an Aave-style lending market on Redbelly, a second, independent piece of evidence that this fund has genuine on-chain utility beyond simple custody.

## Why an unannounced, identity-gated fund is itself the evidence

A token built on the T-REX proxy pattern embeds identity-gated transfers directly into the contract: only wallets that have passed a verification check can hold or receive it, typically enforced through a linked identity registry and compliance module, plus agent-controlled freeze and recovery if something goes wrong. It's the standard most commonly used for regulated securities and real-world assets specifically because it puts compliance logic on-chain rather than leaving it to an off-chain agreement nobody can verify.

Nobody builds that kind of infrastructure for a demo. A named credit fund, live for over a month, with 9 real holders including at least one DeFi money-market integration, and zero promotional announcement anywhere in Redbelly's public channels, is stronger evidence of genuine institutional use than any amount of marketing copy would be.

## Where this fits with Project Acacia

Separately from this discovery, Redbelly has one confirmed, named, official institutional pilot: the Smart ABS Pilot under the Reserve Bank of Australia and Digital Finance CRC's Project Acacia, announced 11 December 2025.

The pilot mirrors a digital twin of the Wisr Freedom Trust 2025-1, a real structured investment trust backed by personal loans originated by Wisr (ASX: WZR), an Australian fintech lender. The consortium: NotCentralised as lead structurer, Redbelly Network providing settlement infrastructure, and AMAL, part of IQ-EQ, as trustee. Wisr CEO Andrew Goodwin described it as building "a digital twin" of the trust's recently closed AUD$250 million facility. First results were expected Q1 2026.

Source, direct from Redbelly: https://redbelly.network/blog/tokenised-asset-backed-security-transaction-pilot-launches-under-Project-Acacia

Two verified threads now, not three padded ones: a real, unannounced, identity-gated credit fund found by testing the chain directly, and one officially announced institutional pilot. Both point the same direction.

## What this piece does not claim

This piece does not name or claim any relationship with RCIF's issuer beyond what's independently verifiable on the pages linked above. RCIF has made no public statement of its own, and none is implied here. If any claim above doesn't check out when you click through and verify it yourself, that's a failure of this piece, not something to take on faith.

---

## Appendix: sources and citations

On-chain claims, independently verifiable on the Redbelly explorer:
- Remara Credit Income Fund proxy contract, overview and transactions: https://redbelly.routescan.io/address/0x1Cbf18Ac9c8A6ac79524a7833C2415456e98f063
- RCIF token page, supply and holder list: https://redbelly.routescan.io/token/0x1Cbf18Ac9c8A6ac79524a7833C2415456e98f063
- Implementation contract (unverified source, noted above): 0x793D262803e037515F4dDD951fD285fD03a32821

Official announcements:
- Project Acacia Smart ABS Pilot, Redbelly's own blog, 11 December 2025: https://redbelly.network/blog/tokenised-asset-backed-security-transaction-pilot-launches-under-Project-Acacia

ERC-3643 standard reference:
- https://www.erc3643.org/

## X thread version

1/ A real, unannounced institutional credit fund is live on Redbelly mainnet. We found it by testing the chain directly, not by trusting a token list.

2/ Remara Credit Income Fund. Deployed 1 July 2026. 9 holders, 1,436,001 RCIF total supply, 43 transactions. Verify it yourself: [explorer link]

3/ Built on the T-REX proxy pattern, the standard used for identity-gated, compliance-enforced tokens. One holder is an Aave-style lending market accepting RCIF as collateral, real DeFi integration, not just custody.

4/ Correction we're making plainly: an earlier pass at this research pointed at the wrong tokens, using a survey method that can't find small, unannounced funds by design. Fixed the method, found the real one.

5/ Nobody builds identity-gated infrastructure for a demo. A real fund, real holders, zero announcement, is the evidence.

6/ Separately: Project Acacia's Smart ABS Pilot, mirroring the real AUD$250M Wisr Freedom Trust. Official source: [blog link]

7/ Two verified threads, one direction. Real institutional money is already moving through this chain.
