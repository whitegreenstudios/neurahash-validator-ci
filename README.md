# neurahash-validator-ci

Runs the NeuraHash stage-S1 **light validator** on GitHub Actions (no GPU), every 15 minutes, as an extra
owner-operated test validator. See `.github/workflows/validator.yml` and the public miner repo's
`docs/RUN_A_VALIDATOR.md`. The validator key is the repository secret `VALIDATOR_KEY`; it is never printed.
