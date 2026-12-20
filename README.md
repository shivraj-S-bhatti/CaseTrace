# Counterfactual consistency in rule-based review

A reviewer asks what would happen if a watchlist match cleared. One rule says the case could pass. A separate rule still requires escalation. Which answer reaches the applicant?

The [synthetic cases](src/lib/cases.ts) carry scores, documents and evidence links. The [policy](src/lib/) routes a case and generates proposed changes in two separate functions.

```text
                 current record
                  /           \\
        chooseAction      buildCounterfactuals
              |                     |
        current route         suggested edit
                                    |
                         apply to a fresh copy
                                    |
                          rerun the full policy
                                    |
                       compare with promised route
```

The last three steps are a proposed consistency check. The current suggestions are written by hand. The application consumes supplied scores. It does not train a fraud model.

## A counterexample to work through

Open [ct-002](src/lib/cases.ts). Keep the fraud score and device count fixed. Increase `sanctionsMatch` to 0.8, read the first suggested outcome, then change the match to 0.1 and trace `chooseAction` again. Which other conditions still apply?

Replaying an edit can establish what the policy would output. Estimating what the edit would do to actual fraud requires a different study.

## Study sequence

1. List each rule, the fields it reads and the order in which it can return.
2. Represent a proposed change as a typed edit. Require the displayed route to equal the route obtained by replay.
3. Vary two flags together. Keep examples where each edit alone fails but the pair succeeds.
4. Change one policy threshold. Identify which explanations and saved reviews are now stale.

## Local walkthrough

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). Inspect the queue, evidence timeline, rule trace and review packet.

[Demo guide](docs/demo-guide.md) · [Source planning](docs/data-sources.md)
