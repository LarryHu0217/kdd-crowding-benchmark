# A Point-in-Time Benchmark for Forecasting Institutional Portfolio Crowding

**Liang Hu and Yinru Shen** · Historical replication artifact · **v1.4.1**

Which portfolios will see the largest rise in overlap with their peers by the next quarter-end? This benchmark ranks 500 portfolios at each filing cutoff. It evaluates Form 13F managers and Form N-PORT fund series separately.

## Download v1.4.1

[Artifact ZIP](https://github.com/LarryHu0217/kdd-crowding-benchmark/releases/download/v1.4.1/kdd-crowding-artifact-v1.4.1.zip) · [SHA-256 file](https://github.com/LarryHu0217/kdd-crowding-benchmark/releases/download/v1.4.1/kdd-crowding-artifact-v1.4.1.zip.sha256) · [Release notes](https://github.com/LarryHu0217/kdd-crowding-benchmark/releases/tag/v1.4.1)

Download both files into an empty directory. The named ZIP contains the benchmark code, frozen historical inputs, scoring examples, environment files and source inventories. GitHub’s automatic source archives contain only the repository snapshot.

## Replay the historical results offline

Use Python 3.11 or later and the `sha256sum` command. On macOS, GNU coreutils provides `sha256sum` if it is missing. Run these commands from the download directory.

```sh
sha256sum -c kdd-crowding-artifact-v1.4.1.zip.sha256
python3 -I -B -m zipfile -e kdd-crowding-artifact-v1.4.1.zip .
cd kdd-crowding-replication
python3 -I -B replay_reviewer.py --output runs/reviewer
```

Use a fresh output directory for each run. The default replay checks 174 files and two scoring examples. It regenerates the timeline and Figures 1–4 as SVGs and reproduces numerical results for Tables 3 and 9–15. It uses saved forecasts and historical outcomes without downloading filings or training models.

Start with `runs/reviewer/replay_receipt.json` for the verification record, `runs/reviewer/tables_3_and_9.txt` for the main comparison and `runs/reviewer/institutions/data/summary.json` for the 13F top-ten analysis.

## Compare a forecast

The two examples cover 2020 Q1 for Form 13F and 2022 Q1 for Form N-PORT. Follow `transition_examples/README.md` inside the ZIP to export features and score a forecast. Use only the information available at the forecast cutoff. The evaluator uses later holdings and follow-up indicators.

Matched NDCG@10 measures ranking quality among portfolios with observed outcomes. Issued gain@10 keeps the original ten slots and leaves missing outcomes unfilled. Report follow-up coverage with both scores.

## Rebuild from source

The README inside the ZIP gives separate instructions for optional PDF rendering, historical panel reconstruction and model fitting. Rebuilding both filing panels requires additional dependencies and about 8 GiB of downloads. The source inventories pin the inputs and their checksums.

## Attribution and scope

Please cite Liang Hu and Yinru Shen, *A Point-in-Time Benchmark for Forecasting Institutional Portfolio Crowding*, artifact v1.4.1, and the relevant data sources. The results describe disclosed holdings overlap. They do not establish trading activity or investment performance.

Project-authored code uses the MIT License. Project-authored documentation and outputs use CC BY 4.0 to the extent of the authors’ rights. See `NOTICE.md` and `LICENSES/` in the ZIP for attribution, third-party terms and exclusions.
