## Problem
Build a customer directory using synthetic data. Display names and statuses, allow selecting a customer, and add a small independent counter to investigate rendering. Keep styling minimal. Do not introduce a router, global store or API library yet.

## Before reading (15 min)
Predict what happens when a component calls its state setter twice in one event. Predict whether a parent update necessarily changes the DOM. Write your hypotheses in the issue.

## Read (35 min)
- https://react.dev/learn/render-and-commit
- https://react.dev/learn/state-as-a-snapshot
- https://react.dev/learn/queueing-a-series-of-state-updates
- https://react.dev/learn/rendering-lists

Mental model: rendering calls components to calculate UI; commit applies necessary changes. State is a snapshot for a particular render. A key participates in component identity among siblings. Strict Mode may repeat render calls in development to expose impurity.

## Implement manually (120 min)
Create typed synthetic customer records, a directory component, customer rows and selection state. Add a counter and compare two ordinary updates with two functional updates. Observe parent/child renders using React DevTools or temporary logging. Reorder rows and inspect identity using stable IDs. Remove diagnostic logging before merging.

## Acceptance criteria
- Customer directory displays at least five fictional customers.
- Selection is reflected in the UI; counter behaves as predicted after investigation.
- Rows use stable keys; no mutation of state during render.
- Type check and build pass.
- Explain the difference between render and commit, state snapshots, batching and functional updates without reading notes.

## Review (45 min)
Ask AI for review without implementation code. Fix correctness problems only. Record observations in the issue.

## Recall (15 min)
What triggers rendering? Why can two setter calls produce one increment? When can a key reset state? What does Strict Mode expose? Commit and open PR. Next: identity and state preservation.
