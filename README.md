# CodecLatch 1.0

[配布ZIPをダウンロード](./CodecLatch-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline Git working-tree encoding preflight

A Shift-JIS file contains byte 0x5c. A person expects a backslash, while Git on this Linux system stages a yen sign. Fresh checkout returns the original 0x5c, even with round-trip checking enabled. Equal file hashes alone cannot establish that Unicode text matches the intended text.

CodecLatch compares explicitly supplied encoded working bytes with an independently confirmed intended UTF-8 snapshot. It actually stages and freshly checks out the file under Git's working-tree-encoding attribute and both native-default and explicit round-trip checking. It also measures a legacy raw blob checked out by an encoding-aware client, and an encoding-aware blob checked out by a modeled legacy client. No existing repository or original file is changed.

## Quick start

Python 3.10+ standard library and trusted installed Git. Tested on Git 2.56.1 and 2.47.3 on Linux; offline, no account or fee. Extract all files.

~~~sh
python codec_latch.py audit examples/generated/job.json
python codec_latch.py export examples/generated/job.json examples/generated/plan-current.json reviewed
python codec_latch.py --git /usr/bin/git audit examples/generated/job.json
python codec_latch.py --git /usr/bin/git export examples/generated/job.json examples/generated/plan-system.json reviewed-system
~~~

Audit intentionally exits 3: the synthetic job contains byte, text and mixed-client risks. A review plan binds to exact input and measured native Git version/matrix; if a different version or outcome is observed, make a new reviewed plan.

Example:
- SHIFT-JIS 5C 7E 81 60: intended backslash, tilde and wave dash. Installed Git stages yen, overline and wave dash. Strict checkout returns original bytes; intended Unicode differs, so hold.
- UTF-16 big-endian BOM and A: default stage succeeds and checkout changes to little endian; explicitly checked round trip refuses the input. Hold even though Unicode agrees.
- ISO-2022-JP with redundant escape designations: default stage ABC and checkout canonicalizes bytes; strict check refuses.
- UTF-16LE declared without BOM but supplied LE BOM: stage refusal. UTF-16LE-BOM, CP932 fullwidth wave and usual UTF-8 controls can qualify for strict readiness when intent and byte roundtrip both agree. Mixed-client risks may remain.

## Your own snapshots

1. Prepare separate byte-preserved working snapshots and independently confirmed intended UTF-8 files without leading BOM. Do not mechanically derive the intended text using the same conversion being tested unless independently verified.
2. Create a job with exact encoding label and explicit regular relative file paths:

~~~json
{"entries":[{"id":"dispatch","encoding":"SHIFT-JIS","working":"dispatch.bin","intended_utf8":"dispatch.utf8"}]}
~~~

3. Run audit. Inspect native stage/checkout outcomes, intended equality and byte hashes. Confirm text with the actual editor/consumer. A byte roundtrip and successful command exit alone do not establish intended text.
4. If you need reviewed local output bytes, copy plan_template and select only strict_ready_for_export entries:

~~~json
{"job_sha256":"copy exact job hash","matrix_sha256":"copy exact measured matrix hash","selected_ids":["dispatch"]}
~~~

5. Export reruns the matrix and verifies its exact version/hash. New staged/ID.utf8 and checkout/ID.bin files hold the native verified results, not a deployed Git index or real checkout. The output directory must not exist. An empty selection creates no payload files. On storage interruption, do not use partial result files.

Audit 0 = no tracked review reasons; 3 = complete review receipt; export 0 = selected artifact readback verified; 2 = refused/error. JSON stdout, diagnostics stderr. Use new filenames for reports; never redirect onto input.

## What is actually measured

All commands use a disposable local Git repo with empty template and fresh private HOME/empty hooks/attributes, system/global config and attributes disabled, explicit SHA-1 format, fixed ordinary path record.txt and isolated indexes. The scratch attribute uses -text plus core.autocrlf=false to isolate encoding from EOL changes. No real repository, commits, user config, hooks, external filter or network. Do not alter production safety settings to match these probes.

- independent_python strictly decodes with Python codecs and admitted BOM rules, compares to intended UTF-8 and checks reencoding bytes. Generic UTF-16 independent reencode preserves the source BOM orientation. Python codec behavior is separate from Git/iconv.
- legacy_raw_stage actually stores raw bytes under no encoding attribute and -text; fresh raw checkout is checked. This models one client ignoring the attribute, rather than executing ancient Git/JGit/libgit2.
- aware.default is the installed Git's native default round-trip policy; aware.strict additionally sets core.checkRoundtripEncoding to the exact declared encoding. Actual stage-zero blob SHA-1 is checked against bytes and the scratch working file removed before real checkout-index, forcing fresh materialization.
- legacy_blob_aware_checkout and aware_blob_legacy_checkout use actual native checkout from the isolated indexes with the opposite policy. The latter uses a strict staged blob if available, otherwise default. Native error or warning is evidence, including exit 0 with conversion diagnostics; output bytes are profiled independently of exit code.
- strict_ready_for_export requires clean strict stage and checkout, stage bytes equal intended UTF-8, checkout exactly matches original working bytes, and independent Python decoding of both raw/checkout agrees with intent. Mixed-client risks can remain even when strict-ready. review_reasons differentiate textual mismatch, native refusals, byte changes and mixed-client risks.

Reports contain SHA-256, length, blob SHA-1 of those exact bytes and native diagnostics, not original/decoded file bodies. A checkout profile's blob identifier is not a claim it is a staged object. No auto-encoding guess, lossy transcoding, replacement characters, input modification or rollout.

## Primary sources and concrete difference

- [Git gitattributes working-tree-encoding](https://git-scm.com/docs/gitattributes#_working_tree_encoding) explains UTF-8 internal storage, UTF-16 aliases, mixed-client concerns and SHIFT-JIS roundtrip issues.
- [Git config core.checkRoundtripEncoding](https://git-scm.com/docs/git-config#Documentation/git-config.txt-corecheckRoundtripEncoding), [convert.c](https://github.com/git/git/blob/master/convert.c) and [Git native encoding tests](https://github.com/git/git/blob/master/t/t0028-working-tree-encoding.sh) document the default SHIFT-JIS list, BOM and byte roundtrip behavior.
- [Git checkout-index](https://git-scm.com/docs/git-checkout-index) describes index materialization. [Python standard encodings](https://docs.python.org/3/library/codecs.html#standard-encodings) describes the separate codecs; installed iconv is also exercised in independent tests.
- EolBerth measures line-ending migrations and explicitly excludes working-tree-encoding. KeyQuay concerns YAML key resolution. README inventory and Masanori-Spec working-tree-encoding search found no directly duplicated native encoding intent/mixed-client workflow. Git already performs conversion/checking; this app adds explicit intended Unicode alongside byte evidence and review-bound artifact export. No market novelty or demand claim.

## Bounds / limits

Trusted local job JSON ≤64 KiB, 1–40 entries, each working or intended file ≤128 KiB and combined ≤4 MiB. Exact keys, unique ASCII IDs, relative ASCII regular snapshot paths of up to six components; no traversal or symlink snapshot components. Intended UTF-8 must be valid without leading BOM. Probe labels UTF-8, UTF-16, UTF-16LE, UTF-16BE, UTF-16LE-BOM, UTF-16BE-BOM, SHIFT-JIS, CP932, ISO-2022-JP, WINDOWS-1252. The allowlist does not promise every native iconv/Git supports all labels; native refusal is a valid finding. Only admitted BOM rules, no guessing. Use trusted installed Git binary for --git; do not point it at arbitrary software. No existing index ingestion, external filters, LFS/submodules, executable inputs, line-ending migration, package install or production configuration changes. Verified only Linux native Git/Python/iconv and synthetic material; other OS/clients, real organizational files, performance and demand unverified. Reports and exports may be confidential; keep local.

## Verification

~~~sh
python tests/oracle.py
python tests/oracle.py --git /usr/bin/git
python tests/guards.py
python tests/fixtures.py rebuilt-examples
~~~

Each installed Git: 40 deterministic independent vectors including valid encoding examples, BOM mismatch, invalid bytes, redundant ISO-2022-JP, Shift-JIS yen/backslash and CP932 wave differences, deliberate wrong intent. Actual Git stage/checkout, separate installed iconv comparisons, repeat audit, strict export byte verification. Each Git version: 36 native-default stage successes, 33 strict stage successes and exact checkout byte matches, 28 staged intended-text matches, five exact byte roundtrips with wrong intent, three default-success/strict-refusal cases, 29 mixed-client risks, 19 legacy-aware refusal/diagnostics, 67 direct iconv/stage comparisons, 27 strict-ready entries and 54 verified export files; exact repeat audit. 34 refusal/control cases. See verification/ for exact version-specific counts. The generated suite uses the public main entry function in process; Git commands always executed as real subprocesses, and packaged user CLI examples were tested through actual CLI processes. Source snapshots unchanged.
