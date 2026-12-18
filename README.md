# Conjecture Triage

An AI system can generate hundreds of research claims quickly, but validating each one in a lab is slow and expensive. This demo shows one simple way to decide where to spend first: rank the claims, then fund them in order until the budget runs out.

> **Demo data only.** All eight claims and every number are invented sample data. They are not real research findings and not claims made by Anthropic or anyone else.

## How it works

For each claim you set:

- **Evidence strength** (0 to 10)
- **Novelty** (0 to 10)
- **Test cost** in thousands of demo dollars (above 0)

Set a budget (default 360, meaning $360k in demo dollars) and click **Rank and fund**.

```
score = evidence × novelty / cost
```

Claims are sorted by score, highest first (ties go to the cheaper claim), and funded in that order. Funding stops at the first claim that does not fit in the remaining budget, so a cheaper claim further down does not jump the queue. The page shows each claim as funded or unfunded, with the total spent and remaining.

After changing an input, the old results are dimmed until you click the button again.

This score is deliberately crude. It ignores uncertainty in the estimates, dependencies between claims and the value of a negative result. It is a starting point for discussion, not a funding method.

## How to run

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

Then visit <http://localhost:8000>.

## Screenshots

![Conjecture triage demo after ranking, five demo claims funded and three unfunded, demo data only](screenshots/desktop.png)

![Conjecture triage demo before ranking, eight demo claims with evidence, novelty and cost inputs, demo data only](screenshots/before.png)
