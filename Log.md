# Log

Append-only chronological record of ingests, queries, and lint passes. Each entry starts with a consistent prefix so it stays greppable: `## [YYYY-MM-DD] <type> | <title>` where `<type>` is `ingest`, `query`, or `lint`.
