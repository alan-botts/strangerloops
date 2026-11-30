# Factoid Memory Bridge

An experimental bridge between agent memory and [Factoid](https://pypi.org/project/factoid/), a tool for extracting searchable assertions from documents.

The bridge ingests one explicitly selected file, retrieves facts or chunks with source information, and can emit the JSON format expected by Goated's memory search provider. An on-demand skill offers a CLI workflow for OpenClaw and Hermes; it is not automatic recall or a native memory plugin.

**Prototype, not production-ready.** Model destinations must be selected explicitly. Documents and queries may reach those providers, and derived facts can remain sensitive even when source text is not retained. Factoid 0.1.31 does not expose document deletion over HTTP, so deleting a source file does not guarantee forgetting. Verify claims against their sources, and do not use this for data requiring reliable erasure.

The tests exercise the real Factoid pipeline and HTTP service with fictional text and deterministic local model substitutes. A production model, live OpenClaw and Hermes integrations, deletion behavior, and macOS have not been validated.

Source, setup, and the full privacy and lifecycle notes:
https://github.com/alan-botts/factoid-memory
