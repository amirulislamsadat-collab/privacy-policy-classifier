# Privacy Policy Clause Classifier — Vercel deployment

CSE440 §1.6 bonus deliverable: a live demo of the project's best-performing model
(**BERT Base**, macro-F1 0.6914 under the policy-disjoint split — see
`PROJECT_CONTEXT.md` §8.1). This is a self-contained Next.js app; it does not import
anything from `code/` at request time. It serves inference itself, in Node.js, via a
locally bundled ONNX export of the fine-tuned weights (`@huggingface/transformers`,
no external API calls, no Hugging Face Hub access at runtime).

## Prerequisites

The model files under `models/bert-privacy-policy/` must exist before this app will
serve real predictions. They are **not produced by this folder** — they come from the
Python training pipeline:

```bash
# from the project root, with the project's .venv activated
python code/train_deploy_model.py                 # trains + saves deploy/model_raw/
pip install "optimum[exporters]" onnx onnxruntime  # one-off, export-only deps
python code/export_deploy_model.py                 # writes deploy/models/bert-privacy-policy/
```

`train_deploy_model.py` retrains only the single winning configuration already
identified in `PROJECT_CONTEXT.md` §8.1 (policy-disjoint split, batch=16, lr=2e-5) —
it does not repeat the full §3.8 hyperparameter search, since that comparison is
already recorded in `logs/training_runs.csv`. Expect the printed test macro-F1 to
land close to 0.6914; retraining is stochastic (dropout, data loader shuffling), so
an exact match isn't guaranteed, but it should be within a few points.

`export_deploy_model.py` converts the PyTorch checkpoint to ONNX and int8-quantizes
it (~110 MB, down from ~440 MB fp32) so the whole app fits comfortably inside
Vercel's serverless function size limit.

## Local development

```bash
cd deploy
npm install
npm run dev
```

Open http://localhost:3000, paste a privacy-policy sentence, and click Classify.
The first request after starting the server is slow (the model loads into memory);
subsequent requests are fast.

## Deploying to Vercel

Once `models/bert-privacy-policy/` is populated:

1. Push this repository to GitHub (or push just this `deploy/` folder as its own repo
  — either works, since the app is self-contained).
2. In Vercel: **Add New Project** → import the repo → if deploying the whole monorepo,
  set **Root Directory** to `deploy`.
3. Framework preset: Next.js (auto-detected). No environment variables are required.
4. Deploy. The model files are bundled into the serverless function automatically via
  `outputFileTracingIncludes` in `next.config.js` — no manual upload step.

Or from the CLI, run from inside `deploy/`:

```bash
npx vercel        # preview deployment
npx vercel --prod # production deployment
```

## How it works

- `lib/classify.ts` — loads the local ONNX model once per warm serverless instance
  (module-level singleton) and runs the `text-classification` pipeline.
- `app/api/predict/route.ts` — POST `{ "text": "..." }` → `{ topLabel, topScore, scores }`.
  Runs on the Node.js runtime (not Edge), since inference needs filesystem access to
  the bundled weights.
- `app/page.tsx` — the UI: a textarea, example clauses, and a bar chart of all 8
  category probabilities.

## Limits and honesty notes

- This model was fine-tuned on English privacy-policy spans from the OPP-115 corpus
  (US company policies). Predictions on very different text (other languages, other
  domains) are not validated.
- Per `PROJECT_CONTEXT.md` decision 10: this tool is an exploratory research demo, not
  a compliance, legal, or safety verdict about any policy or company — the UI footer
  states this explicitly.
- The model only sees the single sentence/clause you paste, not surrounding context
  from the rest of a policy — matching how the classifier was trained (span-level
  input, per `PROJECT_CONTEXT.md` decision 1).
