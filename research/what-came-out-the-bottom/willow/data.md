# A different kind of data: rat's own runs, and the benchmarks as tables

## fetch the public datasets once
# Want: the benchmarks themselves as rows, not papers about them: each task, its buggy code, its tests. snapshot keeps each page of Hugging Face's rows service with its address and SHA-256.
# HumanEvalFix's Python half: 164 functions, each with a planted bug and its tests (bigcode/humanevalpack).
- snapshot -- fetch --url "https://datasets-server.huggingface.co/rows?dataset=bigcode/humanevalpack&config=python&split=test&offset=0&length=100" --to SOURCES/datasets --name humanevalpack-python-000.json
- snapshot -- fetch --url "https://datasets-server.huggingface.co/rows?dataset=bigcode/humanevalpack&config=python&split=test&offset=100&length=100" --to SOURCES/datasets --name humanevalpack-python-100.json
# SWE-bench Lite: 300 issues, each with its gold patch and the tests that must pass (princeton-nlp/SWE-bench_Lite).
- snapshot -- fetch --url "https://datasets-server.huggingface.co/rows?dataset=princeton-nlp/SWE-bench_Lite&config=default&split=test&offset=0&length=100" --to SOURCES/datasets --name swe-bench-lite-000.json
- snapshot -- fetch --url "https://datasets-server.huggingface.co/rows?dataset=princeton-nlp/SWE-bench_Lite&config=default&split=test&offset=100&length=100" --to SOURCES/datasets --name swe-bench-lite-100.json
- snapshot -- fetch --url "https://datasets-server.huggingface.co/rows?dataset=princeton-nlp/SWE-bench_Lite&config=default&split=test&offset=200&length=100" --to SOURCES/datasets --name swe-bench-lite-200.json
# SWE-bench Verified: 500 issues people checked could be solved (princeton-nlp/SWE-bench_Verified).
- snapshot -- fetch --url "https://datasets-server.huggingface.co/rows?dataset=princeton-nlp/SWE-bench_Verified&config=default&split=test&offset=0&length=100" --to SOURCES/datasets --name swe-bench-verified-000.json
- snapshot -- fetch --url "https://datasets-server.huggingface.co/rows?dataset=princeton-nlp/SWE-bench_Verified&config=default&split=test&offset=100&length=100" --to SOURCES/datasets --name swe-bench-verified-100.json
- snapshot -- fetch --url "https://datasets-server.huggingface.co/rows?dataset=princeton-nlp/SWE-bench_Verified&config=default&split=test&offset=200&length=100" --to SOURCES/datasets --name swe-bench-verified-200.json
- snapshot -- fetch --url "https://datasets-server.huggingface.co/rows?dataset=princeton-nlp/SWE-bench_Verified&config=default&split=test&offset=300&length=100" --to SOURCES/datasets --name swe-bench-verified-300.json
- snapshot -- fetch --url "https://datasets-server.huggingface.co/rows?dataset=princeton-nlp/SWE-bench_Verified&config=default&split=test&offset=400&length=100" --to SOURCES/datasets --name swe-bench-verified-400.json

## gather rat's runs
# Want: rat's own run data beside the papers. The 7B hand-off run lives in a scratch folder that won't last, so gather copies each sitting's transcript into the pile, only .txt: its .json is read by json-paths straight from where it is, so the box never holds the raw JSON beside its mirror.
- gather -- --from RUNS/q38 --to PILE/rat-runs/q38-7b --keep .txt

## read them into words
# Want: read the rows of a JSON dataset, into a top folder of its own, datasets, so fair-merge gives the rows their own turn and the 108 papers under read can't crowd them out. json-paths: one passage per record, each value beside its key. The kernel reads only the first 500 characters of a line, so a long patch or problem statement is cut there.
- json-paths -- mirror --from SOURCES/datasets --to PILE/datasets
# Want: rat's results, its JSON read the same way: the plant runs kept in rat's repo, and the QuixBugs runs gathered above.
- json-paths -- mirror --from RAT/results --to PILE/read/rat-results
- json-paths -- mirror --from RUNS/q38 --to PILE/read/rat-runs
