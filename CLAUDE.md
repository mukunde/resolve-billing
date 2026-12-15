# ResolveBilling — agent instructions

- Read the constitution (`.specify/memory/constitution.md`) before any
  change; it is authoritative and these lines must not contradict it. Then
  read `docs/contract/README.md` and the contract of every capability the
  change affects, and of those that depend on it.
- Read `docs/adr/` before touching an architectural boundary; the ADRs are
  authoritative. Today ADR-006 holds: no agent framework, no loop, no tool on
  the main pipeline -- and a model only acts within bounds the code sets
  (constitution, principle V).
- Deterministic rules run before any model call. Human approval comes
  before any financial mutation. Neither is negotiable.
- A change is done only with the evidence its kind calls for: a behaviour
  change is measured on the eval suite (`evals/`), and the existing cases
  still pass in CI.
- Everything in this repository — code, README, ADRs, docs, commit
  messages — is in English. Customer messages in evaluation cases and
  fixtures, and quoted third-party text, keep their own language.
- Before committing, run what CI runs (`CONTRIBUTING.md`, section 3):
  `ruff check .`, `pytest -q`,
  `python -m evals.runner --engine mock --min-fully-correct 51 --baseline evals/baselines/mock.json`
  and `python -m evals.coverage --check`.
- While working, run one file or one test rather than the whole suite:
  `pytest tests/unit/test_masking.py -q`, or
  `pytest tests/unit/test_masking.py -k "<part of a test name>"`; `pytest -m "not e2e"`
  skips the tests that start the service as a real process.
- Never commit `PLAN.md`, `notes/`, `.env` or any credential.
