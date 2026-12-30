# Line 35 Order Acceptance Simulator

A web-based microworld for studying how humans (and LLM agents) seek information and make accept / reject decisions on customer orders under incomplete information.

- `index.html`: the simulator (single file, runs in the browser).
- `oa-parameters.html`: research parameters: rules, economics, the four information categories, the 10 rounds with their hidden parameters, Monte Carlo benchmarks and realized outcomes, and data recorded.

Each of the 10 rounds presents one pending order; the participant can look up inventory, supply chain, machine condition, market, and product price and cost information through three levels of clicks (category → item → product, raw material or machine), rates their confidence (0–100%) in on-time material, no breakdown and no more profitable new order, then accepts or rejects it. Each round is one production day (9 h). All three uncertainties are at about 75% in every round; payoffs differ. A breakdown fails every order scheduled that day and costs a $5,000 repair. The day, with orders already committed to other customers, is then simulated: after the decision is confirmed, the raw material delivery, a breakdown and any new orders are drawn at random from the round's true probabilities, so each participant experiences their own luck (all random draws are recorded). Feedback shows only what happened. All data are downloaded once, after round 10, as three files (Events.csv, Episode.json, Summary.csv; progress is backed up in the browser in case the page is closed), including the optimal decision rate and expected utility gap against an exact expected-value benchmark.

Before running with participants, set `SHOW_RESEARCH_TOOLS = false` in `index.html` (it shows the design label and expected values on each round, and allows `?round=N`).
