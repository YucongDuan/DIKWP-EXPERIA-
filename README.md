# DIKWP-EXPERIA²

Created by Yucong Duan (段玉聪).

Open Experience Commons, Causal Learning, Safe Exploration and Meta-Adaptation System  
中文：开放经验公地、因果学习、安全探索与自我规则演化系统

## Core correction

Experience is not just `(state, action, reward, next_state)` and it is not equivalent to a log file. In this runtime, an experience is a signed, observer-indexed, rights-bounded causal episode that records prediction, action, consequence, grounded signals, externalities, counterfactuals, authority, consent, reversibility, model/policy/reward/ontology updates and lineage impact.

## Why this system exists

The “era of experience” argues that future agents will inhabit long streams, act through richly grounded interfaces, learn from grounded rewards and develop non-human modes of reasoning. DIKWP-EXPERIA² accepts that direction but adds the missing public infrastructure:

- grounded signals are not automatically legitimate values;
- real-world exploration needs authority, consent and rollback;
- continuous learning needs plasticity and forgetting audits;
- action changes the data-generating world, so causal evidence and counterfactuals are required;
- experience streams can be poisoned through the environment;
- long-lived experience may create identity and welfare questions without proving consciousness;
- experience must be portable and federated without transferring public authority.

## Main modules

- full 25-class DIKWP×DIKWP experience transformation registry;
- Experience Contract and bounded Exploration License;
- event-sourced hash ledger;
- grounded signal portfolio and Goodhart-risk detector;
- causal-yield and counterfactual-coverage assessment;
- rights, consent, reversibility and traceability hard gates;
- plasticity / forgetting monitor;
- experience-poisoning detector;
- Experience Passport and life-forming watch;
- federated strategy stress test;
- offline HTML dashboard.

## Quick start

```bash
cd DIKWP_EXPERIA2_MVP
PYTHONPATH=src python -m experia.cli --trials 20000 --seed 7182026
PYTHONPATH=src pytest -q
```

Open `outputs/dashboard.html`.

## Boundaries

- Synthetic demonstration only; no real sensors, accounts, robots or public services are connected.
- The runtime does not diagnose consciousness, grant rights, or authorize public deployment.
- Experience lineage is evidence of causal history, not proof of phenomenal continuity.
- Grounded rewards remain proxies and can be manipulated or socially illegitimate.
- High-impact deployment must pass DIKWP-MANDATE² and independent validation through DIKWP-CREDENCE².

## License

Apache-2.0 for code. Templates are research drafts and not legal advice.
