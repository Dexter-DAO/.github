<p align="center">
  <a href="https://dexter.cash">
    <img src="https://raw.githubusercontent.com/Dexter-DAO/dexter-x402-sdk/main/assets/dexter-wordmark.svg" alt="Dexter" width="320">
  </a>
</p>

<h1 align="center">The first to split the account from the key.</h1>

Today the key or the login is treated as the account, so whoever steals it can empty it. Dexter separates the two. A Dexter Account keeps one address, its balance and its open commitments while the keys, people and software that operate it are replaced. The owner sets what each of them can spend, and an outside lender can back a single order while its money stays in its own account.

On December 21, 2026, a script on Solana devnet held every classical key of a Dexter Account set up for the post-quantum switch. It took none of the Account's 10,000 Test USD. Two guardians, signing with post-quantum keys the script did not hold, then moved the Account to a new owner key at the same address. [Read the record](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-21/README.md)

Dexter Labs Corporation builds this on Solana and calls the architecture principal-centric accounting. The Account programs run on devnet with test tokens, and no outside firm has reviewed them yet. OpenDexter and supplier Tabs still use the earlier Vault program on Solana mainnet.

[dexter.cash](https://dexter.cash) · [Papers](https://dexter.cash/papers) · [Evidence](https://github.com/Dexter-DAO/dexter-article-evidence) · [Technical reference (llms.txt)](https://dexter.cash/llms.txt) · [Documentation](https://docs.dexter.cash/docs/)

## Evidence

[dexter-article-evidence](https://github.com/Dexter-DAO/dexter-article-evidence) holds twelve dated releases, from November 6 through December 22, 2026.

- [December 22](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-22/README.md): critical information sealed against an attacker who holds every classical key. The test ran off chain on synthetic content, in 1,401 scripted steps.
- [December 21](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-21/README.md): every classical key forged at once, with ML-DSA-87 keys for owners and guardians, in 2,278 devnet transactions.
- [December 15](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-15/README.md): Dexter's first post-quantum run, seven hours and 1,915 devnet transactions.
- Earlier releases: [December 9](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-09/README.md) · [December 6](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-06/README.md) · [December 5](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-05/README.md) · [December 3](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-03/README.md) · [December 1](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-12-01/README.md) · [November 19](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-11-19/README.md) · [November 18](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-11-18/README.md) · [November 17](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-11-17/README.md) · [November 6](https://github.com/Dexter-DAO/dexter-article-evidence/blob/main/releases/2026-11-06/README.md)

## Filings and standards

- SEC File No. S7-2026-30: [comment letter on the transfer agent rules](https://dexter.cash/papers/sec-transfer-agent-rules), December 15, 2026, replacing the letter filed December 8.
- CFTC RIN 3038-AF80: [comment letter on crypto asset markets](https://dexter.cash/papers/cftc-crypto-asset-markets), December 14, 2026, posted as [CFTC-2026-2179-0115](https://www.regulations.gov/comment/CFTC-2026-2179-0115).
- Nicholas Sander has two active IETF Internet-Drafts, [Open Tabs](https://datatracker.ietf.org/doc/draft-sander-open-tabs/) and [Open Tabs Passkey Authorization](https://datatracker.ietf.org/doc/draft-sander-open-tabs-passkey/).
- [sRFC #18, Account Continuity](https://github.com/solana-foundation/SRFCs/discussions/18) is a draft Solana standard for accounts that outlive every key and fail small. Patents are pending and licensing terms are deferred.
- [x402 PR #1527](https://github.com/x402-foundation/x402/pull/1527) added smart-wallet verification to x402. Nicholas Sander wrote it, and the x402 maintainers merged it on May 28, 2026.

## Public repositories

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
