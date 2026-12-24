# RecordTether 1.0

[配布ZIPをダウンロード](./RecordTether-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline TOML array-of-tables ownership review

A configuration section `[queues.cache]` does not carry its own queue ID. Under TOML 1.0, it belongs to the last preceding `[[queues]]` element. A copied or rearranged block can therefore keep every setting while changing which queue it configures, with no TOML syntax error.

RecordTether compares two valid, restricted TOML files. It identifies a child table with a unique identical typed payload at a different stable record ID, reports both owners and source header lines, and can relocate selected eligible blocks in the newer file back below their previous owners. It preserves the bytes of every source block and verifies the entire result using a real TOML parser against the intended ownership-only change.

A match is evidence for review, not proof of author intent. The same table moved to a new owner may be intentional. A duplicated payload is ambiguous; an occupied or missing former owner is not repaired.

## Quick start

Python 3.11+ (standard library only). No installation of dependencies, network access, account, or hosted service needed.

```sh
python record_tether.py audit examples/before.toml examples/after.toml
python record_tether.py restore examples/before.toml examples/after.toml examples/partial-plan.json reviewed.toml
```

1. Run audit on the two versions. IDs default to the direct bare key `id` in each array element. Use `--id-key name` if that is genuinely a unique, stable identifier in both versions.
2. Review the candidates, especially the old/new owner ID, array ordinal (zero-based), 1-based source header line, and the eligible/blocked reason. Stable ID comparison is type-sensitive: integer 7 and string "7" are distinct. Record reordering alone is not drift.
3. Copy the report's `plan_template` into a separate JSON file. Add the candidate_id strings you approve to selections. Preserve both source SHA-256 hashes and id_key. The default selections list is empty, and an empty restore is refused.
4. Run restore with the same inputs, the plan and a new .toml destination. Inspect the new config in your normal consuming application before using it. Neither original file is modified. Existing destinations are refused.

Audit returns JSON to stdout and exit 0 for successful analysis. Optional `--fail-on-attention` returns 3 when there are changed-owner candidates, changing ambiguous ownership multisets, unmatched payload groups or added/removed record IDs. It is not a general config diff: unrelated ordinary settings, parent scalar changes, record ordering and duplicate-payload groups with equal owner multisets do not independently trigger attention. Refusal is exit 2/stderr. Restore returns a JSON receipt on success. Never redirect stdout to either input file.

## Synthetic example

The fictional queue dispatcher contains north, south and west queues, plus a separate interleaved workers array.

- The byte-identical `queues.cache` block was relocated from north to south. This is a unique eligible candidate.
- The equivalent `queues.alert` block moved west to north with altered comment/spacing. Typed payload is unchanged, raw block hash is different. Eligible.
- Two different limits were swapped between north and south. Each is an identifiable candidate, but neither can be restored individually into an occupied child table. Both are blocked.
- Identical schedule payloads belonged to north and south; now south and west. A duplicate payload offers no unique historical correspondence, so the group is reported as ambiguous and never selectable.
- Reordering rows does not change stable record IDs. Interleaved workers.logging still has the same owner. Parent revision 1→2 remains untouched.

The included partial plan restores cache only; the all plan restores both eligible blocks while preserving the deliberately unresolved limits/schedules. The file names "all" refer only to eligible moves, not all differences.

## Mechanics and safety boundary

All inputs are parsed by Python tomllib. A separate conservative physical-line scanner reconstructs the typed full tree and must agree with tomllib before any match is reported. Direct child groups are matched by root array name, child table name and canonical typed content (not merely the digest). Key order, legal numeric spelling, comments and spacing do not alter payload equality. A unique unchanged payload that changed stable owner is a candidate. Nonunique groups remain ambiguous; unmatched payloads are recorded without guessing whether a value was edited, removed or added.

An explicit restore plan is bound to the exact two source SHA-256s and candidate signatures. Each chosen entire source block in the newer file is relocated after the previous owner's array header block (before its following section). A block runs from its header through the line before the next header; this includes its intervening/trailing comments and blank lines. Preamble before the first header stays fixed. Comments are not semantically interpreted, so inspect their placement after a move. Neither block text nor line endings are normalized. Unselected blocks preserve relative order. The actual restored TOML must exactly match the newer typed tree with only the chosen child values moved, including unchanged array ordering and unrelated settings. Also verifies all source block bytes and selected target locations. No cyclic/multi-slot occupied repair or automatic decisions.

The JSON includes hashes, key names, owner IDs, ordinals and line numbers rather than ordinary payload values. Hashes are not anonymization, and IDs/keys/source files may be confidential. This is an offline integrity tool, not an application schema validator or authorization to deploy any configuration.

## Primary sources and difference

- [TOML 1.0 specification, Array of Tables](https://toml.io/en/v1.0.0.html#array-of-tables): references to an array-of-tables use its most recently defined element; this is the source of the ownership drift.
- [Python tomllib](https://docs.python.org/3.13/library/tomllib.html): independently parses the actual file into typed values, not source ownership evidence or a repair plan. This tool adds physical-block ownership comparison by stable ID, ambiguity/occupancy reporting and verified selective relocation.
- [GitLab Runner advanced configuration](https://docs.gitlab.com/runner/configuration/advanced-configuration/) / [Docker executor](https://docs.gitlab.com/runner/executors/docker/): real configuration layouts use repeated runner records and per-runner child tables. These illustrate the problem category; RecordTether is not a Runner validator, and many real Runner configs use unsupported nested/typed values. The synthetic example has no runner URLs or credentials.
- A limited local README and Masanori-Spec GitHub repository search for TOML and array-of-tables found no directly overlapping previous project. Prior schema, YAML merge and SQLite name-scope tools address different formats/semantics. This is a concrete workflow differentiation, not a claim of exhaustive novelty.

## Supported subset

Trusted UTF-8 TOML 1.0, no BOM, terminal LF/CRLF required (empty file allowed). 1 MiB per input/plan, at most 20,000 physical lines, 8,192 characters per line, 2,000 blocks including preamble. Bare ASCII keys and headers; ordinary root settings and ordinary dotted table headers up to 8 components, root-only array headers `[[name]]`, direct normal child tables `[name.child]`. Space around dots in normal headers is permitted; spaces inside outer brackets are conservatively refused. Every array row in both files needs an explicit unique direct stable ID key (nonempty string up to 128 non-control characters or signed 64-bit integer; bool not accepted). IDs are trusted labels, not intrinsic immutable identities; renaming one can make the result look like a new owner.

One physical assignment per line with a single bare key. Values: strings, signed 64-bit integers, booleans and arrays of those, up to 8 nesting levels (including nested scalar arrays). One-line TOML string syntax supported, with TOML escaping. No dotted/quoted keys, inline tables, floats, dates/times, multiline constructs, nested arrays of tables or deeper child tables beneath arrays. Unsupported forms are refused rather than partially analyzed. Not a complete TOML formatter, schema validator, semantic diff or production deployment manager.

## Verification

```sh
python tests/oracle.py
python tests/cli_guards.py
```

The independent model generator creates both versions, interleaves separate arrays and ordinary tables, varies order, comments, integer spelling, LF/CRLF, strings vs integers and true vs 1. Each of Python 3.12.16 and 3.13.5 ran 180 paired configs: 360 input and 180 restored actual tomllib parses, 13,668 source child line/hash receipts, 4,376 changed-owner candidates, 2,015 blocked, 360 ambiguous groups, 909 same-owner matches, 1,658 unmatched groups, 1,303 selected restores, 8,345 source blocks retained and 180 deterministic result/receipt checks. Each ran 30 actual CLI audit/restore pairs. Current Python additionally compared 540 native parses with the already installed pip-vendored Tomli 2.3.2; Tomli and tomllib share implementation lineage, so the independently generated typed configuration/ownership oracle is the independent reference. No GitLab Runner or third-party deployment/GUI was run. Actual organization-specific config compatibility and demand remain unverified.

58 actual CLI refusals and reproducible results are in verification/.

Rebuild the synthetic examples from a clean directory:

```sh
python tests/fixtures.py rebuilt
python record_tether.py audit rebuilt/before.toml rebuilt/after.toml > rebuilt/audit.json
python tests/make_plans.py rebuilt
python record_tether.py restore rebuilt/before.toml rebuilt/after.toml rebuilt/partial-plan.json rebuilt/partial-restored.toml > rebuilt/partial-receipt.json
python record_tether.py restore rebuilt/before.toml rebuilt/after.toml rebuilt/all-plan.json rebuilt/all-restored.toml > rebuilt/all-receipt.json
```
