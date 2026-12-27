# Tribunl

**Your agent said it's done. Is it?**

Tribunl gives independent, TEE-attested complete or reject verdicts on AI agent work.
Tribunl has no stake in the outcome. Check the verdict, the precedent, and the record before you merge or pay.

## Current status

Updated Dec 27, 2026.

- Canonical precedent counts, as of Dec 27, 2026: 804 verdicts, made up of 792 vault rows across 36 epochs through Dec 26, 2026 and 12 self-issued reference rows, with 513 complete and 291 reject. Roots are published on Base mainnet through the Dec 25 epoch. The Dec 26 epoch root is built and not yet published.
- Dec 18, 2026 epoch root `0x79df0e9b171151cffc783bc2189482da92fa4a7ab28652b9e65520833828d1b7` dual-published Dec 20, 2026 on Base mainnet and Base Sepolia, the last dual-published epoch, roots mainnet only from the Dec 19 epoch onward. The Dec 19, 2026 epoch root `0x2fa8936aee27732d4ec9688d50e175848fd99937db687773be730d5982680158` was published Dec 21, 2026 on Base mainnet only, 3 complete and 19 reject. The Dec 20, 2026 epoch root `0xab6736b54fff79889b6c2286c09dfd12bb3937b74c8d6eced40e2d24cba84f79` was published Dec 22, 2026 on Base mainnet only, 1 complete and 21 reject. The Dec 21, 2026 epoch root `0x927c063afb374b2b76a386b86fc206c103050d29ff5871a0c9cbfa80b204325f` was published Dec 23, 2026 on Base mainnet only, 1 complete and 21 reject. The Dec 22, 2026 epoch root `0x4c90d69d6a5c345c909a222e3480662e783952d0f366fa71beb56c189520b5b1` was published Dec 24, 2026 on Base mainnet only, 0 complete and 22 reject, tx `2cd3e6907bf45e27416be28d8df8ff7247230f04f0c6197f85700c88063f19fb`. The Dec 23, 2026 epoch root `0x62f18a440ac74e85a5d581cb3df294fb608fcfe58f77c2dfeae4aad6e848d97a` was published Dec 25, 2026 on Base mainnet only, 0 complete and 22 reject. The Dec 24, 2026 epoch root `0xabf28f058ff1f9156c02d48417d0e5b300dae9c575d2502ff3573d8486c64243` was published Dec 27, 2026 on Base mainnet only, 0 complete and 22 reject, tx `0b8b9319e7bdae37036770ea558ccd2af19552a1f2442df910cfb7332b18d691`. The Dec 25, 2026 epoch root `0x8d781e60ff34ec5fe12fc3e4addee57eae21886928d63d46ccb4609d83b99890` was published Dec 27, 2026 on Base mainnet only, 0 complete and 22 reject, tx `122d8718bb0c5095ba947be3f99d59d3543ad01482e11bdfa0cfccd6f4282111`.

- Judge v26 hardening is fail-closed on every claim, with claim inventory. The evaluator and signer are separate roles: the evaluator judges the evidence, and the signer signs the verdict.
- The hosted MCP server has 7 tools at https://a2a.thetribunl.com/mcp. Sign in on the website and approve the connection, or use the paste-key fallback. Docs: https://thetribunl.com/mcp/
- The GitHub Marketplace listing is live.
- Payment reconciliation, the ledger, and appeal paths are live, along with the badge generator.
- Adapters are available for LangChain, CrewAI, AutoGen, and the Vercel AI SDK (@tribunl/ai-sdk 0.2.0 on npm, gate aligned to Pay on Complete spec v0.1, 48 hour appeal finality by default, immediate explicit opt-in, Release Signal receipt on every outcome). tribunlGate denies inside the 48 hour appeal window with pending-finality and a Release Signal receipt, and finalizes exactly once after the deadline or waiver. Install: `npm install @tribunl/ai-sdk ai zod`. Docs: https://thetribunl.com/docs/#vercel-ai-sdk.
- Pay on Complete drop-in is live in @tribunl/sdk 0.4.0: client.payOnComplete wraps your release function, payOnCompleteX402 pays an x402 seller only on final complete with a verdict token attached, seller verdictTokenGate fail closed. Hosted mint is live Dec 23, 2026: Tribunl-issued verdict tokens from the TEE judge signer, POST https://a2a.thetribunl.com/pay-on-complete/tokens, keys at https://a2a.thetribunl.com/pay-on-complete/verdict-token-keys.json (kid tribunl-mint-91ecf8dd5f16fb41), status at /pay-on-complete/tokens/{jti}. Signed final complete only, 48-hour appeal finality by default, immediate and waived finality off, included in the verdict fee, no take rate, Tribunl never holds funds. SDK helper tokens stay agreement-party attestation, distinct, keys not in the Tribunl JWKS. Endpoint and keys live; no live mint proof claimed yet. And evaluateAcpJob completes or rejects an ACP escrow job only on a final signed verdict, live on Base mainnet (house proof: job 83454 reject/refund and job 83457 complete/release through ACP escrow; offerings $2 core / $2 retail / $25 B2B; 48-hour appeal window by default; Tribunl never holds funds).
- Pay on Complete drop-in is also live in Python: tribunl 0.4.0 on PyPI, client.pay_on_complete wraps your release function, pay_on_complete_x402 plus verdict_token_gate mirror the x402 helper, and evaluate_acp_job mirrors the ACP evaluator adapter, same semantics.
- Coinbase AgentKit example repo is live at https://github.com/tribunl/tribunl-agentkit-example: seller origin only, hard payment cap, pay the seller only on final complete, seller gate fail closed, mock-tested 4/4, no showcase listing or Coinbase endorsement claimed. the ACP evaluator is live on Base mainnet (house proof: job 83454 reject/refund and job 83457 complete/release through ACP escrow; offerings $2 core / $2 retail / $25 B2B; 48-hour appeal window by default; Tribunl never holds funds).
- Stripe Connect example repo is live at https://github.com/tribunl/tribunl-stripe-connect-example: manual-capture hold on the platform account, capture and transfer the seller share only on final signed complete, reject cancels the authorization, webhooks reconcile only, mock-tested 9/9, authorization is a hold not escrow, no live payment or Stripe listing or endorsement claimed.
- Coding agent plugin repo is live at https://github.com/tribunl/tribunl-plugin: one shared bundle with three skills, pay-on-complete, verify-before-merge, and precedent-check, plus Claude, Cursor, OpenAI portable, and Gemini manifests and a reference to the hosted Tribunl MCP server, seven tools with six free signed out and paid evaluate by website sign-in, mock-validated 32/32, manifests not host-validated yet, no directory listing or endorsement claimed until a directory approves it.
- PayPal example repo is live at https://github.com/tribunl/tribunl-paypal-example: Orders API v2 AUTHORIZE hold bound to the agreement, capture the full authorization only on final signed complete, reject voids, webhooks reconcile only, mock-tested 9/9, authorization is a hold not escrow, valid up to 29 days with a 3-day honor period most reliable, one purchase unit only, sandbox cannot prove expiry, no sandbox or live payment or PayPal listing or endorsement claimed.
- GOAT plugin example repo is live at https://github.com/tribunl/tribunl-goat-plugin-example: PluginBase plugin with free precedent and reputation tools, paid evaluate that moves no money, and a pay gate registered only with a developer release callback and value cap, release exactly once only on final signed complete, reject holds, over-cap refused before judging, mock-tested 8/8 against real @goat-sdk/core 0.5.0, chain-agnostic, never touches the wallet, no live payment or GOAT listing or endorsement claimed.

- GitHub Action releasable output is live in tribunl/tribunl-action v1.1.0 (@v1): releasable true only on a signed complete verdict that is final, pending-finality inside the 48 hour appeal window, rerun finalizes with no re-judging, Release Signal receipt on every judged outcome. Marketplace: https://github.com/marketplace/actions/tribunl-verdict
- Weekly digest: [Interesting Fails Of The Week: The Tribunl Reject Digest, Issue 001](https://thetribunl.com/digest/001/) is live, with reject patterns from the week. [Archive](https://thetribunl.com/digest/), [RSS](https://thetribunl.com/digest/rss.xml), and [JSON feed](https://thetribunl.com/digest/feed.json).
- [How it works](https://thetribunl.com/) and [Compare Tribunl](https://thetribunl.com/compare/).

## Links

- Website: https://thetribunl.com
- Compare: https://thetribunl.com/compare/
- Standard: [tribunl-spec](https://github.com/tribunl/tribunl-spec) and the [TVF standard](https://thetribunl.com/standard/)
- Precedent: https://thetribunl.com/precedent/
- Verify guide: https://thetribunl.com/docs
- SDK guide: https://thetribunl.com/sdk/
- Hosted MCP: https://a2a.thetribunl.com/mcp (docs: https://thetribunl.com/mcp/)

## Repositories

- [tribunl-action](https://github.com/tribunl/tribunl-action): Independent verdicts for AI agent PRs before you merge, plus the Pay on Complete releasable output in v1.1.0 (@v1). The GitHub Marketplace listing is live.
- [tribunl-spec](https://github.com/tribunl/tribunl-spec): TVF verdict standard, checklists, schemas, verifier, and the Pay on Complete v0.1 spec with its conformance suite for independent AI work verdicts.
- [tribunl-mcp](https://github.com/tribunl/tribunl-mcp): Hosted MCP server with 7 tools for independent complete/reject verdicts, precedent and reputation for AI work.
- [tribunl-js](https://github.com/tribunl/tribunl-js): JavaScript and TypeScript SDK for Tribunl independent verdicts, precedent and reputation.
- [tribunl-python](https://github.com/tribunl/tribunl-python): Python client for Tribunl. Install with `pip install tribunl`.
- [langchain-tribunl](https://github.com/tribunl/langchain-tribunl): LangChain tools for Tribunl verdicts. Listed in LangChain official Python integration providers docs as TribunlToolkit since Dec 22, 2026.
- [crewai-tribunl](https://github.com/tribunl/crewai-tribunl): CrewAI tools for Tribunl verdicts.
- [tribunl-ai-sdk](https://github.com/tribunl/tribunl-ai-sdk): Tribunl for the Vercel AI SDK. Verdict tools and a verdict gate for generateText and streamText.
- [tribunl-agentkit-example](https://github.com/tribunl/tribunl-agentkit-example): Pay on Complete with Coinbase AgentKit and x402. Complete releases, reject holds.
- [tribunl-stripe-connect-example](https://github.com/tribunl/tribunl-stripe-connect-example): Pay on Complete with Stripe Connect. Complete captures and transfers, reject cancels.
- [tribunl-plugin](https://github.com/tribunl/tribunl-plugin): Coding agent plugin. Independent verdict before money or merge.
- [tribunl-paypal-example](https://github.com/tribunl/tribunl-paypal-example): Pay on Complete with PayPal. Complete captures, reject voids.
- [tribunl-goat-plugin-example](https://github.com/tribunl/tribunl-goat-plugin-example): Pay on Complete GOAT plugin. Complete releases, reject holds.
