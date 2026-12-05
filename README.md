# s1-review-tiny

Tiny ONNX model from the PIA/VSQ Review Lab on movahedi.ca.
Live demo: https://movahedi.ca/tools/pia-vsq-review-lab/

## What it is

A tiny linear model. One MatMul. It runs in the browser.
It picks one of three review actions for a synthetic case:
approve, hold, or abstain (escalate).

Rules stay in code on the site. The model makes one fuzzy choice.
It is a teaching demo for AI review and overfitting controls.
It is not a review tool for real files.

## Files

- `model.onnx` (250 bytes, sha256 d109ec3ac20e10099f35dde52d098f757b6de7e7909f736c0ee31fa9b426185f)
- `config.json` (input and output contract)
- `eval-report.json` (benchmark record and limits)
- `LICENSE` (MIT)
- `DISCLAIMER.md` (read it before use)

## Contract

Input `features`: float32, shape [1, 7].
Output `scores`: float32, three scores.
Pick is argmax. Order: approve, hold, abstain.

## Limits

Exploratory only. Trained and tested on synthetic cases.
Benchmark holdout was n=1000 with accuracy 1.0 and flip rate 0.0.
Those features were separable by construction.
That score proves nothing about real reviews.
The model will miss novel risk. Do not rely on it.

## Licence and disclaimer

MIT licence. Provided AS IS, with no warranty.
No accuracy, fitness, or legal advice is offered.
You assume all risk from use. See DISCLAIMER.md.
