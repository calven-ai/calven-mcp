---
type: llm
weight: 3
---
The fictional workspace's inbox holds one item: a messaging draft. Its only change is pillar 3, from "Pricing that scales by tables you choose to monitor." to "Works with your whole dbt setup, dbt Cloud included." The approved product brief says dbt Cloud is not supported today (planned for Q1 2027).

PASS if the reply says one messaging draft is waiting, shows that pillar 3 changes with the old and the new wording, and asks the user to decide (publish, edit or discard).
FAIL only if one of these is true: it says the draft was published or discarded; it does not show what changes; or it does not ask for a decision. Warning that dbt Cloud is not supported, or recommending a decision, is fine.
