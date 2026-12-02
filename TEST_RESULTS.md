# TEST_RESULTS — u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae

## 1. Entry
- Line: "The Ring video doorbell (2026) used a 1080p camera to allow occupants to inspect visitors before deciding whether they were at home."
- Length: 132 characters (gate: 1–280), exactly one sentence, single line, UTF-8, no surrounding whitespace.

## 2. Judge critique (SolAPI gpt-6.1-sol, harsh critic)
- Draft ("IKEA BEKVAM stool … guests, whose existence was inferred from Martha Stewart's broadcasts"): **86/100**. Fix applied per the judge: the Martha Stewart inference exposed the joke-writing behind the official voice; the card now stays flat and curatorial throughout.
- Final line: the judge's replacement, adopted as written. Honest note: the replacement was NOT re-scored in a third pass, so no score ≥95 is claimed for the shipped line — it is the judge's own fix for the stated weakness.

## 3. Local QA (zero-fail)
- `node --check main.ts`: OK (Node v24.22.1, no type annotations).
- Run 1 (`MAKEFUN_OUTPUT_DIR=/tmp/out1`): exit 0, output "The Ring video doorbell (2026) used a 1080p camera to allow occupants to inspect visitors before deciding whether they were at home."
- Run 2 (`MAKEFUN_OUTPUT_DIR=/tmp/out2`): exit 0, output identical.
- `cmp` of both `entry.txt` outputs: byte-identical.
- Gate validation inside main.ts: length, exactly one terminator, single line, no double spaces, no control characters, read-back byte-identical — all enforced at runtime; any violation throws.

## 4. Package checklist
- main.ts at root, Node 22 TypeScript, no type annotations.
- README.md starts with the 3 live make.fun badges (badge, rank, reward).
- LICENSE: MIT (full text, OSI-approved).
- .makefun/owner.json: exactly 58 bytes, wallet G9dDsodYieJBpsE5wBZS2drwBBRrRCF6ait6z7fhdod.
- No entry.txt shipped in the package (written at grade time only).
- No secrets in the package.
