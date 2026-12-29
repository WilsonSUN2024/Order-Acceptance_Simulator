# Line 35 Order Acceptance Simulator

A web-based microworld for studying how humans (and LLM agents) seek information and make accept / reject decisions on customer orders under incomplete information.

- `index.html`: the simulator (single file, runs in the browser).
- `oa-parameters.html`: research parameters: rules, economics, the four information categories, the 10 rounds with their hidden parameters, Monte Carlo benchmarks and realized outcomes, and data recorded.

Each of the 10 rounds presents one pending order; the participant can look up inventory, supply chain, machine condition, market, and product price and cost information through three levels of clicks (category → item → product, raw material, machine or area), rates their confidence (0–100%) in on-time material, no breakdown and no more profitable new order, then accepts or rejects it. All three uncertainties are at about 50% in every round; payoffs differ. The next 3 production days, with orders already committed to other customers, are then simulated with pre-drawn outcomes (raw material delivery, breakdowns, new orders), identical for every participant. Feedback shows only what happened. All data are downloaded once, after round 10, as three files (Events.csv, Episode.json, Summary.csv; progress is backed up in the browser in case the page is closed), including the optimal decision rate and expected utility gap against a Monte Carlo benchmark.

Before running with participants, set `SHOW_RESEARCH_TOOLS = false` in `index.html` (it shows the design label and expected values on each round, and allows `?round=N`).
