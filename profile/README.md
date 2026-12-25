<p align="center">
  <a href="https://dexter.cash">
    <img src="https://raw.githubusercontent.com/Dexter-DAO/dexter-x402-sdk/main/assets/dexter-wordmark.svg" alt="Dexter" width="320">
  </a>
</p>

<h1 align="center">The First to Split the Account From the Key</h1>

An agent can propose anything. Nothing is owed until one transaction confirms three things together: the owner's permission, the money set aside for those exact terms, and the seller's acceptance. If any one is missing, nothing happens and no money is held. Once a seller has earned its payment, it can collect, even if the agent has been fired or the key replaced. And even someone holding every ordinary key can't get past [the limits the owner set](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-24/every-classical-key-forged-limits-held-ml-dsa-87/README.md).

On December 24, 2026, a 9-hour, 38-minute test on Solana devnet gave a scripted forger every classical key on each tested Dexter Account (build `b96760ee`, 3,021 finalized transactions, 95 of 95 pre-stated figures held). On every Account that listed quantum-safe guardians (two ML-DSA-87 guardians on each protected buyer Account with one post-quantum vote approving alongside a classical guardian; three on Account 9), every request by the forged keys to raise its spending limit, replace its owner key or weaken its protection was refused, even when nobody answered. On the control without them, the same requests landed and it lost everything. Per Account, of 10,000 Test USD deposited: `200.00` taken where nobody answered, `282.08` taken where guardians came late after two waits, `0` taken on Account 9 (`9,999` Test USD at onset after the owner paid `1` at setup), and `10,000.00` taken on the unprotected control. This is a test of build `b96760ee` on this schedule, run by Dexter's own script and checked by an AI reviewer Dexter runs. [Read the record](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-24/every-classical-key-forged-limits-held-ml-dsa-87/README.md) · [Errata](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-24/every-classical-key-forged-limits-held-ml-dsa-87/ERRATA.md)

Dexter Labs Corporation builds this on Solana and calls the architecture principal-centric accounting. The Account programs run on devnet with test tokens, and no outside firm has audited them. OpenDexter and supplier Tabs still use the earlier Vault program on Solana mainnet.

[dexter.cash](https://dexter.cash) · [Papers](https://dexter.cash/papers) · [Evidence](https://github.com/Dexter-DAO/dexter-article-evidence) · [Claims Map](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/CLAIMS.md) · [Technical Reference (llms.txt)](https://dexter.cash/llms.txt) · [Documentation](https://docs.dexter.cash/docs/)

## Evidence

[dexter-article-evidence](https://github.com/Dexter-DAO/dexter-article-evidence) holds fourteen dated releases, from November 6 through December 24, 2026, mapped across [sixteen falsifiable claims](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/CLAIMS.md).

- [December 24 (devnet)](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-24/every-classical-key-forged-limits-held-ml-dsa-87/README.md): every classical key forged at once, long quantum run (`b96760ee`, 3,021 devnet transactions, 95/95 pre-stated figures held; limits held even when nobody answered on Accounts listing two ML-DSA-87 guardians).
- [December 24 (off chain)](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-24/README.md): critical information sealed against an attacker who holds every classical key, with reader and approver checks (29 configurations, 1,887 scripted steps, Bitcoin block `981434`).
- [December 23](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-23/README.md): sealed information with reader check (28 configurations, 1,645 scripted steps).
- [December 22](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-22/README.md): first sealed-information run (26 configurations, 1,401 scripted steps).
- [December 21](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-21/README.md): every classical key forged at once, ML-DSA-87 follow-up (`29b76ec9`, 2,278 devnet transactions).
- [December 15](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-15/README.md): Dexter's first post-quantum run, seven hours and 1,915 devnet transactions.
- Earlier releases: [December 9](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-09/README.md) · [December 6](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-06/README.md) · [December 5](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-05/README.md) · [December 3](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-03/README.md) · [December 1](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-01/README.md) · [November 19](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-11-19/README.md) · [November 18](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-11-18/README.md) · [November 17](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-11-17/README.md) · [November 6](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-11-06/README.md)

## Filings and Standards

- SEC File No. S7-2026-30: [comment letter on the transfer agent rules](https://dexter.cash/papers/sec-transfer-agent-rules), December 15, 2026, replacing the letter filed December 8.
- CFTC RIN 3038-AF80: [comment letter on crypto asset markets](https://dexter.cash/papers/cftc-crypto-asset-markets), December 14, 2026, posted as [CFTC-2026-2179-0115](https://www.regulations.gov/comment/CFTC-2026-2179-0115).
- Nicholas Sander has two active IETF Internet-Drafts, [Open Tabs](https://datatracker.ietf.org/doc/draft-sander-open-tabs/) and [Open Tabs Passkey Authorization](https://datatracker.ietf.org/doc/draft-sander-open-tabs-passkey/).
- [sRFC #18, Account Continuity](https://github.com/solana-foundation/SRFCs/discussions/18) is a draft Solana standard for accounts that outlive every key and fail small. Patents are pending and licensing terms are deferred.
- [x402 PR #1527](https://github.com/x402-foundation/x402/pull/1527) added smart-wallet verification to x402. Nicholas Sander wrote it, and the x402 maintainers merged it on May 28, 2026.

## Public Repositories

| Repository | Contents |
| --- | --- |
| [dexter-article-evidence](https://github.com/Dexter-DAO/dexter-article-evidence) | Execution records, verifiers and the November 19 Account program source. |
| [dexter-stress-test](https://github.com/Dexter-DAO/dexter-stress-test) | The AI Balance Sheet: interactive 3D stress test of 2026-2032 AI infrastructure credit contagion ([stress.dexter.cash](https://stress.dexter.cash)), calibrated to 60 documents across 51 SEC filings. |
| [dexter-connect](https://github.com/Dexter-DAO/dexter-connect) | Passkey sign-in and owner-approved actions for web apps that use a Dexter Account. |
| [dexter-x402-sdk](https://github.com/Dexter-DAO/dexter-x402-sdk) | MIT-licensed TypeScript SDK for x402 payments, seller middleware and supplier Tabs. |
| [opendexter-ide](https://github.com/Dexter-DAO/opendexter-ide) | OpenDexter plugins and CLI for ChatGPT, Codex, Claude Code, Cursor and other MCP clients, within limits the owner sets. |
| [dexter-mcp](https://github.com/Dexter-DAO/dexter-mcp) | Source of the hosted MCP servers behind OpenDexter. |
| [world-chain-bridge](https://github.com/Dexter-DAO/world-chain-bridge) | World Chain state verified on Solana, with two mainnet proofs to check offline. |
| [demos](https://github.com/Dexter-DAO/demos) | Two recorded cases with source: financing a job, and World ID on Solana. |
