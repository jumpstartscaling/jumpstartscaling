# jumpstartscaling source dossier

[Source revision](https://github.com/jumpstartscaling/jumpstartscaling/commit/66286597ae5e7530dc72b26961db1de8b2f807f4) · GitHub ID 1133162410

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 1,007 tracked paths at the checked commit. It contains 11 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Initialize storage at startup](https://github.com/jumpstartscaling/jumpstartscaling/blob/66286597ae5e7530dc72b26961db1de8b2f807f4/python-api/app/main.py#L22-L22) — The application awaits database initialization inside the registered FastAPI lifespan function.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Initialize storage at startup](https://github.com/jumpstartscaling/jumpstartscaling/tree/66286597ae5e7530dc72b26961db1de8b2f807f4/python-api/app) · [line 22](https://github.com/jumpstartscaling/jumpstartscaling/blob/66286597ae5e7530dc72b26961db1de8b2f807f4/python-api/app/main.py#L22-L22)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `bf1f0d658b82c25cef87492c6c0e08d2c3a5a99e` and the count with 1,007 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse 66286597ae5e7530dc72b26961db1de8b2f807f4^{tree}
# Count tracked entries
git ls-tree -r -z --name-only 66286597ae5e7530dc72b26961db1de8b2f807f4 | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read initialize storage at startup
git show 66286597ae5e7530dc72b26961db1de8b2f807f4:python-api/app/main.py | nl -ba | sed -n '20,24p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
