# Read again: the datasets into their own folder, rat runs as text only

# A different kind of data: rat's own runs, and the benchmarks as tables

## point at rat's results
# Want: rat's plant results read where they live, text only: gather --point lists the .txt and .md in rat's results folder, and the box reads them by that list (kernel move --from results=@LIST); its .json is read by json-paths below, so the raw JSON is never served beside its mirror.
- gather -- --from RAT/results --to LISTS --keep .txt,.md --point

## gather rat's runs
# Want: rat's own run data beside the papers. The 7B hand-off run lives in a scratch folder that won't last, so gather copies each sitting's transcript into the pile, only .txt: its .json is read by json-paths straight from where it is, so the box never holds the raw JSON beside its mirror.
- gather -- --from RUNS/q38 --to PILE/rat-runs/q38-7b --keep .txt

## read them into words
# Want: read the rows of a JSON dataset, into a top folder of its own, datasets, so fair-merge gives the rows their own turn and the 108 papers under read can't crowd them out. json-paths: one passage per record, each value beside its key. The kernel reads only the first 500 characters of a line, so a long patch or problem statement is cut there.
- json-paths -- mirror --from SOURCES/datasets --to PILE/datasets
# Want: rat's results, its JSON read the same way: the plant runs kept in rat's repo, and the QuixBugs runs gathered above.
- json-paths -- mirror --from RAT/results --to PILE/read/rat-results
- json-paths -- mirror --from RUNS/q38 --to PILE/read/rat-runs
