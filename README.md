# Misty Lens

**MISTY1 · KASUMI · Related-Key**

A browser-only lab that runs real MISTY1 and KASUMI side by side, maps the design changes between them, and executes the seven-round related-key sandwich distinguisher from Dunkelman, Keller, and Shamir.

> **Not production cryptography — a teaching demo.** The ciphers are hand-rolled for inspection and conformance-tested against their specifications. The browser executes the reduced-round distinguisher, not the full key-recovery attack.

## What It Is

MISTY1 is a 64-bit block cipher with a 128-bit key, designed with provable lower bounds against linear and differential cryptanalysis. KASUMI is the modified MISTY1 design standardized for 3G cellular systems. Its simpler linear key schedule, altered FI, and changed FL placement made hardware implementation easier, but also enabled a practical-time attack in the related-key model.

The security model matters: the 2010 attack requires access to encryptions and decryptions under four keys whose differences are chosen by the attacker. Deployed A5/3 does not expose that oracle, so this is a result about KASUMI's design margin, not a method for decrypting live GSM calls.

## Exhibits

1. **The Two Ciphers** — Encrypt or decrypt one 64-bit block under one 128-bit key with both real implementations. Runtime badges execute 2 RFC 2994 MISTY1 vectors and 4 TS 35.203 KASUMI vectors, including the 50-iteration set.
2. **The Diff** — Inspect aligned MISTY1 and KASUMI structures. Selecting the key schedule, FI, or FL highlights both versions and explains what changed and how it contributes to the lost security argument.
3. **The Attack** — Run the CRYPTO 2010 adaptive quartet over rounds 1–7 with four related keys. KASUMI produces the predicted difference while the MISTY1 control does not. The plaintexts were picked because they work for KASUMI, where a random one matches only about once in 2^14 tries, so the single MISTY1 miss is an illustration and not evidence of resistance. Breaking one bit of the key relation rejects the input and retires the verdict.
4. **Honesty panel** — Keeps the successful distinguisher beside the limitation: related keys are required, and this is not a live-call break.
5. **Later results** — Records two theoretical attacks on full MISTY1: Todo's CRYPTO 2015 integral attack (2^63.58 chosen plaintexts, about 2^121 work) and Bar-On and Keller's [CRYPTO 2016 attack](https://doi.org/10.1007/978-3-662-53018-4_16) (the full codebook, about 2^69.5 encryptions).

## When to Use It

- Use it to study how small structural edits can invalidate a proof tied to an exact cipher design.
- Use it to inspect FI, FO, FL, key expansion, and Feistel round ordering against real outputs.
- Use it to teach related-key and sandwich/boomerang attacks without claiming a deployed-network exploit.
- Do **not** use this code to protect data or implement A5/3, GEA3, f8, or f9 in production.

## Live Demo

**https://systemslibrarian.github.io/crypto-lab-misty-lens/**

Compare a shared block, select each changed component, and run a right quartet entirely in the browser.

## What Can Go Wrong

- **Confusing equal dimensions with equal security** — both designs have eight rounds, 64-bit blocks, and 128-bit keys, but the MISTY1 bounds do not transfer to KASUMI.
- **Overclaiming the attack** — the full result uses four related keys and adaptive chosen data; a passive GSM listener does not receive that capability.
- **Mistaking the browser exhibit for full recovery** — this lab executes the seven-round distinguisher. It reports, but does not run, the full eight-round key-recovery work.
- **Using educational implementations operationally** — the code prioritizes transparency and is not constant-time or independently audited.

## Real-World Usage

KASUMI was used by A5/3 for GSM confidentiality, GEA3 for GPRS confidentiality, and the f8/f9 confidentiality and integrity algorithms in UMTS. The lab implements the KASUMI block cipher itself, not those surrounding modes or a radio interception system.

## How to Run Locally

```bash
npm install
npm run dev
npm test
npm run build
npx playwright install chromium
npm run test:a11y
```

The Vite development URL includes the project base path: `http://localhost:5173/crypto-lab-misty-lens/` when that port is available.

## Further reading

<!-- BEGIN GENERATED FURTHER READING -->

The research papers and specifications behind this lab: where each construction comes from, the attacks and analyses that test it, and the standards it follows. Each note says what that source adds to this lab.

- **Original MISTY paper.** Mitsuru Matsui. New block encryption algorithm MISTY. Fast Software Encryption (FSE ’97), Lecture Notes in Computer Science, pp. 54–68, 1997. [doi:10.1007/bfb0052334](https://doi.org/10.1007/bfb0052334). The designer’s paper that introduced MISTY. MISTY’s lower bounds against linear and differential cryptanalysis are the security argument that the Diff exhibit shows does not carry over to KASUMI’s changed key schedule, FI and FL.
- **MISTY1 specification.** H. Ohta, M. Matsui. A Description of the MISTY1 Encryption Algorithm. RFC 2994, 2000. [doi:10.17487/RFC2994](https://doi.org/10.17487/RFC2994). The historical MISTY1 algorithm description; an Informational RFC.
- **Original boomerang attack.** David Wagner. The Boomerang Attack. Fast Software Encryption (FSE ’99), Lecture Notes in Computer Science, pp. 156–170, 1999. [doi:10.1007/3-540-48519-8_12](https://doi.org/10.1007/3-540-48519-8_12). The paper that introduced the boomerang attack. The Attack exhibit runs a related-key form of its procedure: encrypt a plaintext pair, add a fixed difference to both ciphertexts, decrypt under the other two keys and check whether the input difference comes back.
- **Earlier related-key attack on full KASUMI.** Eli Biham, Orr Dunkelman, Nathan Keller. A Related-Key Rectangle Attack on the Full KASUMI. Advances in Cryptology – ASIACRYPT 2005, Lecture Notes in Computer Science, pp. 443–461, 2005. [doi:10.1007/11593447_24](https://doi.org/10.1007/11593447_24). A related-key rectangle attack on all eight rounds of KASUMI, published five years before the practical-time attack in the next entry; it works in the same related-key model as the Attack exhibit.
- **Related-key sandwich attack on KASUMI.** Orr Dunkelman, Nathan Keller, Adi Shamir. A Practical-Time Related-Key Attack on the KASUMI Cryptosystem Used in GSM and 3G Telephony. Journal of Cryptology 27(4), pp. 824–849, 2014. [doi:10.1007/s00145-013-9154-9](https://doi.org/10.1007/s00145-013-9154-9). Journal version of the CRYPTO 2010 paper this lab follows. A new sandwich attack gives a distinguisher for seven of KASUMI’s eight rounds and, with four related keys, recovers the full 128-bit key in practical time; the authors conclude that the changes from MISTY to KASUMI made a much weaker cipher. The Attack exhibit runs that seven-round distinguisher, and the Diff exhibit traces those changes.
- **Integral attack on full MISTY1.** Yosuke Todo. Integral Cryptanalysis on Full MISTY1. Journal of Cryptology 30(3), pp. 920–959, 2017. [doi:10.1007/s00145-016-9240-x](https://doi.org/10.1007/s00145-016-9240-x). Journal version of Todo’s CRYPTO 2015 paper on integral cryptanalysis of all eight rounds of MISTY1. The Attack exhibit reports this theoretical full-round result under Later result, with figures from the conference version.

<!-- END GENERATED FURTHER READING -->

The page and this list share `src/reading.json`. Run `npm run reading:write` in the application directory after editing it; the build runs `npm run reading:check`. [The verification record](docs/doi-verification.json) records bibliographic metadata and editions. Existing cryptographic code and dated research claims are unchanged.

## Related Demos

<!-- BEGIN GENERATED RELATED DEMOS -->

- [Return Path](https://systemslibrarian.github.io/crypto-lab-return-path/)
- [Matsui Line](https://systemslibrarian.github.io/crypto-lab-matsui-line/)
- [Biham Lens](https://systemslibrarian.github.io/crypto-lab-biham-lens/)
- [Feistel Forge](https://systemslibrarian.github.io/crypto-lab-feistel-forge/)
- [Air Stream](https://systemslibrarian.github.io/crypto-lab-air-stream/)

<!-- END GENERATED RELATED DEMOS -->

## Build & Verify

- **16 unit tests** exercise both cipher directions, strict input boundaries, all 6 specification KAT fixtures, runtime KAT summaries, the exact four-key relation, and four live right-quartet fixtures.
- [`src/misty1/vectors.ts`](src/misty1/vectors.ts) pins both ECB blocks from RFC 2994 Appendix A.
- [`src/kasumi/vectors.ts`](src/kasumi/vectors.ts) pins the four core-cipher sets from 3GPP TS 35.203.
- [`e2e/claims.spec.ts`](e2e/claims.spec.ts) independently recomputes the displayed quartet difference, tests retirement on an invalid relation, and requires the negative claim beside a successful fixture.
- [`e2e/a11y.spec.ts`](e2e/a11y.spec.ts) drives every meaningful state at desktop and 380px through axe WCAG 2.1 A/AA plus measured text, non-text, focus, scrolling, and reflow checks.

## Performance

Single-block encryption and the pinned seven-round quartet complete synchronously in the browser. The reported full attack costs roughly 2^26 total data, 2^32 time, and 2^30 bytes of memory; those costs are cited, not executed here.

---

*One of the browser demos in the [Crypto Lab](https://crypto-lab.systemslibrarian.dev/) suite.*

*"So whether you eat or drink or whatever you do, do it all for the glory of God." — 1 Corinthians 10:31*
