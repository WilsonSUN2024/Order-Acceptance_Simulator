# Line 35 Order Acceptance Simulator

A web-based microworld for studying how humans (and LLM agents) seek information and make accept / reject decisions on customer orders under incomplete information.

- `index.html`: the simulator (single file, runs in the browser).
- `oa-parameters.html`: research parameters: rules, economics, the four information categories, the 10 rounds with their hidden parameters, Monte Carlo benchmarks and realized outcomes, and data recorded.

Each of the 10 rounds presents one pending order; the participant can look up inventory, supply chain, machine condition and market information through three levels of clicks (category → item → product, material, supplier, machine or area), then accepts or rejects it. The next 3 production days, with orders already committed to other customers, are then simulated with pre-drawn outcomes (raw material delivery, breakdowns, new orders), identical for every participant. Feedback shows only what happened. Data are downloaded after each round (CSV + JSON) and as a summary CSV after round 10, including the optimal decision rate and expected utility gap against a Monte Carlo benchmark.

Before running with participants, set `SHOW_RESEARCH_TOOLS = false` in `index.html` (it shows the design label and expected values on each round, and allows `?round=N`).
