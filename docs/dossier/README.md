# jumpstartscaling source dossier

[Source revision](https://github.com/jumpstartscaling/jumpstartscaling/commit/66286597ae5e7530dc72b26961db1de8b2f807f4) · GitHub ID 1133162410

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 1,007 tracked paths at the checked commit. It contains 11 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Initialize storage at startup](https://github.com/jumpstartscaling/jumpstartscaling/blob/66286597ae5e7530dc72b26961db1de8b2f807f4/python-api/app/main.py#L22-L22) — The application awaits database initialization inside the registered FastAPI lifespan function.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.
