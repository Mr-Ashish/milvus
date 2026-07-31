# Luffy review memory — `Mr-Ashish/milvus`

Cumulative notes from Luffy PR reviews (repo-local).

## Review run pr1-runlocal-a1
- Source: `Mr-Ashish/milvus` PR #1
- Status: success
- Model: openai/gpt-4.1-mini
- Verdict: COMMENT
- Blocking: - None
- Summary: This PR moves WAL insert body parsing into the `FunctionRunnerManager` and optimizes it by skipping parsing when no runner-backed functions are present in the schema. The changes affect insert message materialization paths and provide test coverage with mock insert messages in multiple test suites. The PR passes CI checks with no visible errors.
- Trigger:

## Review run pr2-runlocal-a1
- Source: `Mr-Ashish/milvus` PR #2
- Status: success
- Model: openai/gpt-4.1-mini
- Verdict: APPROVE
- Blocking: - None
- Summary: This PR raises the proxy limits for bloom_match filter blobs from 32 MiB to 64 MiB, effectively increasing the maximum number of members representable at the default false-positive rate from ~24M to ~48.6M. It adjusts client, config, and documentation accordingly and adds guidance for handling cases where the bloom filter exceeds the new size limit with a suggested minimum false positive rate. The changes are consistent with the upstream Milvus PR #51962 and include test coverage to verify sizing and rejection behavior.
- Trigger:
