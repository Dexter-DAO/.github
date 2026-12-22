<p align="center">
  <a href="https://dexter.cash">
    <img src="https://raw.githubusercontent.com/Dexter-DAO/dexter-x402-sdk/main/assets/dexter-wordmark.svg" alt="Dexter" width="320">
  </a>
</p>

<h1 align="center">Principal-Centric Accounting on Solana</h1>

Dexter Labs Corporation builds **principal-centric accounting** on Solana: continuing financial accounts that outlive every key, bound compromise loss through graded authority and post-quantum recovery, and let owners, lenders, and sellers bind commercial commitments in one transaction while capital stays in its owner's account. People and businesses can operate their accounts directly, authorize other people, or authorize software agents within explicit limits.

The [evidence library](https://github.com/Dexter-DAO/dexter-article-evidence) publishes reproducible execution records, program source, and verifiers through December 22, 2026 (current Dexter Account programs are pre-mainnet and unaudited; earlier Vault demos ran on Solana mainnet). Regulatory comment letters filed with the SEC (`File No. S7-2026-30`) and CFTC (`RIN 3038-AF80`, `CFTC-2026-2179-0115`) are published word for word at [dexter.cash/papers](https://dexter.cash/papers).

[dexter.cash](https://dexter.cash) · [Public filings](https://dexter.cash/papers) · [Evidence library](https://github.com/Dexter-DAO/dexter-article-evidence) · [Technical reference (llms.txt)](https://dexter.cash/llms.txt) · [Documentation](https://docs.dexter.cash/docs/)

## Public repositories

| Project | Purpose |
| --- | --- |
| [dexter-article-evidence](https://github.com/Dexter-DAO/dexter-article-evidence) | Execution records, verifiers, and November 19 Account program source, including the December 22 sealed-information test (off chain, 1,401 steps), the December 21 post-quantum devnet run (2,278 transactions), the December 14-15 post-quantum devnet run (1,915 transactions), December 9 passkey compromise run, and December 6 fail-small run. |
| [dexter-connect](https://github.com/Dexter-DAO/dexter-connect) | Passkey sign-in and owner-approved account actions for web applications. |
| [dexter-x402-sdk](https://github.com/Dexter-DAO/dexter-x402-sdk) | MIT-licensed TypeScript SDK for paid HTTP requests, supplier Tabs, and x402 settlement ([upstream smart-wallet verification PR #1527](https://github.com/x402-foundation/x402/pull/1527)). |
| [opendexter-ide](https://github.com/Dexter-DAO/opendexter-ide) | Connect a Dexter account to ChatGPT, Codex, Claude Code, Cursor, and other MCP clients within owner-set limits. |
| [dexter-mcp](https://github.com/Dexter-DAO/dexter-mcp) | Hosted MCP runtime and account tools. |
| [world-chain-bridge](https://github.com/Dexter-DAO/world-chain-bridge) | World Chain state verification on Solana with public proofs and verification instructions. |

## Standards and specifications

- [sRFC #18: Account Continuity](https://github.com/solana-foundation/SRFCs/discussions/18): Proposed Solana standard for accounts that outlive every key and fail small (patents pending; licensing deferred).
- [Open Tabs Internet-Drafts](https://datatracker.ietf.org/doc/draft-sander-open-tabs/) and [passkey authorization](https://datatracker.ietf.org/doc/draft-sander-open-tabs-passkey/): IETF specifications authored by Nicholas Sander.
