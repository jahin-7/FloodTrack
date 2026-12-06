# Contributing to FloodTrack

Thanks for taking the time to help. Bug reports, fixes, docs and ideas are all welcome.

## Before you start

- For anything bigger than a small fix, open an issue first so we can agree on the approach before you spend time on it.
- Check the [open issues](https://github.com/jahin-7/FloodTrack/issues) so you don't duplicate work.
- Found a security problem? Don't open a public issue. Email jahinrashid7@gmail.com instead.

## Setting up

The project currently lives in the `FloodTrack_B_Complete/` folder:

```bash
cd FloodTrack_B_Complete
python -m pip install -r requirements.txt
python scripts/run_pipeline.py --config config/smoke_test.yaml   # offline smoke run
streamlit run dashboard/app.py
```

Real Copernicus runs need `CDSE_CLIENT_ID` / `CDSE_CLIENT_SECRET` in your environment. Never put them in a file you commit.

## Making a change

1. Fork the repo and create a branch from `master` (for example `fix/short-description`).
2. Keep each PR to one change. Small PRs get reviewed faster.
3. Write commit messages that say what changed and why, in plain words.
4. Update the README or docs if behaviour changes.

## Checks

Run these before opening a PR:

```bash
cd FloodTrack_B_Complete && python -m pytest -q tests
```

## Project rules

- **No post-event reference data as inputs.** EMSR927, UNOSAT, later OSM edits and other official post-event maps are for evaluation only. See `docs/SOURCE_LINKS_AND_RULES.md` and the limitations section of the README.
- Keep the wording honest: a radar-change candidate is a candidate, not a confirmed flood or closed road. Don't add copy that overstates what the pipeline knows.
- Don't commit downloaded scenes or `outputs/`. They're large and regenerable.
- Credit any new dataset in the README's **Data credits** with its licence.

## Pull requests

Fill in the PR template, link the issue it closes (`Closes #12`), and add screenshots for anything visual. I'll review as soon as I can and may ask for changes. That's normal, not a rejection.

By contributing you agree that your work is released under this repository's licence, and that you'll follow the [Code of Conduct](CODE_OF_CONDUCT.md).
