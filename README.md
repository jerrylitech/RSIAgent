# RSIAgent

**Recursive self-improvement over the agent engineering stack.**

Seven stage agents run small loops, each owning one slice of the stack with its own budget and
local metric. One global loop reads the results, decides where the next round is spent, and a
promotion gate decides what is allowed to reach production weights.

> Small loops optimize locally. The big loop allocates attention. The gate keeps performance
> monotonic: nothing reaches production weights without passing it.

## Loop

| Stage agent | Small-loop objective | Local metric |
|---|---|---|
| AgentDataAgent | data repair: mixtures, cleaning, dedup | coverage, leakage |
| AgentModelAgent | architecture probes and ablations | scaling slope, cost curve |
| AgentTrainAgent | post-training mix and RL settings | business set, out-of-domain slices |
| AgentInferAgent | routing, batching, quantization | TTFT, throughput |
| AgentHarnessAgent | tool routing and recovery policy | task success |
| AgentEvalAgent | failure slices, adversarial sets | regression detection rate |
| AgentOpsAgent | alerts and rollback policy | MTTR, error-budget burn |

## Contract

1. **Monotonicity** — only a gate-passed candidate updates weights; a failed round retries the
   process instead of shipping a half-applied change.
2. **Budget** — every round has a hard cost ceiling; hitting it aborts the round.
3. **Rollback** — every promotion keeps the previous checkpoint and a replay suite.

## Status

This repository currently holds the design and its public project page. The loop is described as
a contract, not as measured results.

Project page: <https://jerrylitech.github.io/RSIAgent/>
