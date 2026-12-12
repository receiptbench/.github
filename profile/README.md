<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-horizontal-dark.svg">
    <img src="logo-horizontal-light.svg" alt="ReceiptBench logo" width="320">
  </picture>
</p>

<h3 align="center">Comparable numbers. Actual receipts.</h3>

<p align="center">An open benchmark standard for local AI: pinned harnesses, signed bundles and raw data you can check.</p>

<p align="center">
  <a href="https://receiptbench.dev">Website</a> &middot;
  <a href="https://huggingface.co/receiptbench">Hugging Face</a> &middot;
  <a href="https://huggingface.co/datasets/receiptbench/results">Results dataset</a> &middot;
  <a href="https://github.com/receiptbench/receiptbench">Code</a> &middot;
  <a href="https://x.com/Beast_Llama_">X</a>
</p>

## What ReceiptBench Is

Most local AI benchmark numbers leave out the harness version, the settings and the raw output, so nobody can check them or compare them.

ReceiptBench runs two existing harnesses, [sparklab](https://github.com/harshilmathur/sparklab) and [tool-eval-bench](https://github.com/SeraphimSerapis/tool-eval-bench), unmodified and pinned by commit, against your own model server. Every run is written on your machine as one `.rbz` archive signed with your ed25519 key, together with the raw harness output and the rig details (GPU, driver, engine, quant and model file hashes). Anyone can recompute the metrics and run `receiptbench validate` locally.

The signature shows a bundle was not edited after it was signed. It does not prove the numbers are real, so quality scores stay labeled self-reported until an independent rerun.

Code is Apache-2.0. Results are CC-BY-4.0.

## How to Submit

You need [uv](https://docs.astral.sh/uv/) and a model server with an OpenAI-compatible API.

```sh
# Optional 3-minute local smoke test (Tier 1, unranked, never uploads)
uvx --from "receiptbench[hub]==0.3.0" receiptbench run --quick

# Full Certified run (about 20 to 35 minutes on fast GPUs), then open a submission pull request
uvx --from "receiptbench[hub]==0.3.0" receiptbench run --submit
```

`--submit` signs you in to Hugging Face with a device code. Before uploading, the CLI lists every file in the bundle and asks you to confirm. A bot checks open submission pull requests twice an hour and publishes passing runs as Harness-valid.

Full command options are on the [submit page](https://receiptbench.dev/submit). Using an agent? Point it at [receiptbench.dev/agents.md](https://receiptbench.dev/agents.md).

## Certification Ladder

| Level | Meaning | Ranked |
| --- | --- | --- |
| Submitted | Legacy level. Public historical receipt accepted under the previous checks. | No |
| Harness-valid | The automated bot checks passed and the bot published the receipt. | Yes |
| Verified | A different account re-ran it and matched within tolerance. A maintainer records this by hand; hardware is not checked. | Yes |
| Reference | Maintainers ran it on reference hardware, checked by an outside verifier. | Yes |

## Help Shape the Standard

ReceiptBench starts as a framework and a working tool, not a finished rulebook. If you run local AI every day, your input on which scenarios count, what hardware to cover and how verification should work is welcome. Open an issue or a pull request on [receiptbench/receiptbench](https://github.com/receiptbench/receiptbench), or submit a run and say what felt off.
