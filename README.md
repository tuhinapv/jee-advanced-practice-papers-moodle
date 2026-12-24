# jee-advanced-practice-papers-moodle

## Resuming generation on another computer

Commit and push the batch-generation manifests and their matching
`.jee*_batch_generation/` directories along with the Moodle XMLs. These
checkpoints are intentionally not ignored; they contain the state needed by
`--resume`.

The batch specs and reference papers are maintained in sibling repositories.
For the current specs, clone `academic-content-pipeline`,
`question-papers-vault`, and this repository as sibling directories, preserving
those directory names. The reference inputs are
`2026-1-english.pdf` and `2026-2-english.pdf` in
`question-papers-vault/previous-year-question-bank/jee-advanced/2026/`.
Rerun the original generation command with `--resume`, using the same specs,
prompts, and generation settings; do not use `--force`.