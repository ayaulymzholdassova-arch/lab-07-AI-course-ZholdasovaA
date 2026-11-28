# DECOMPOSITION — the task in named parts, before any code

# Lab 07 — Task Decomposition

## 1. Problem Definition

The goal is to find the best ordering policy for a shop using three approaches:
- Order-up-to sweep
- Value iteration
- Q-learning

All three methods must be compared using the same shop, discount factor, scoring rule and random seeds.

## 2. Subproblem Identification

### Subproblem 1: Shop Environment
- Inputs: Shop parameters, demand probabilities, initial stock.
- Outputs: Daily sales, remaining stock and reward.
- Constraints: Stock cannot exceed capacity.
- Assumptions: Orders arrive immediately and unmet demand is lost.

### Subproblem 2: Order-up-to Sweep
- Inputs: Shop environment, discount factor and random seeds.
- Outputs: Best order-up-to level.
- Constraints: Only levels from 0 to capacity are tested.
- Assumptions: The method uses simulation without a transition model.

### Subproblem 3: Value Iteration
- Inputs: Transition probabilities, expected rewards and discount factor.
- Outputs: Optimal value function and ordering policy.
- Constraints: Only legal actions are allowed; gamma must be below 1.
- Assumptions: The transition model is known.

### Subproblem 4: Q-learning
- Inputs: Shop environment, learning rate, exploration rate and random seed.
- Outputs: Learned Q-table and ordering policy.
- Constraints: Only legal actions can be selected.
- Assumptions: The agent learns from daily experience without knowing the transition table.

### Subproblem 5: Evaluation and Comparison
- Inputs: Policies from all three methods, shop parameters and gamma.
- Outputs: Expected discounted return, regret, runtime and comparison tables.
- Constraints: All methods use the same scoring rule and ten seeds.
- Assumptions: The exact expected return provides a fair comparison.

### Subproblem 6: Sensitivity Analysis
- Inputs: Original shop and a modified delivery fee.
- Outputs: Comparison of policies under different conditions.
- Constraints: Only one condition is changed at a time.
- Assumptions: Other shop parameters remain unchanged.

## 3. Data Flow

The shop environment provides the parameters and rewards.

The order-up-to sweep uses simulations.
Value iteration uses the transition model.
Q-learning uses experience from the environment.

All three methods produce policies. These policies are evaluated using the same exact scoring function. Finally, the results are compared using regret, learning experience and computational cost.

## 4. Alternative Decomposition

An alternative was to divide the task by programming language functions. This was rejected because it does not clearly separate the three problem-solving approaches or explain their different inputs and outputs.

The selected decomposition separates the environment, decision-making methods, evaluation and sensitivity analysis. This makes the comparison easier to understand.


**Commit this file to your fork before you touch the notebook.** The commit order is part of the
evidence: this document is meant to be written *before* any code, from the task as the README states it.
(The GitHub web editor is enough: open this file in your fork, edit, commit.)

**The task you are decomposing:** *Given the shop, obtain an ordering policy by each of three routes
(order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one
condition of the shop changes, and recommend one route in writing.*

The guiding questions are prompts, not a form. Write in your own words; a table is fine where it is clearer.

## 1. The subproblems

(Dimension: Subproblem Identification and Boundaries.)

- Break the task into named subproblems. For each: what does it do, in one or two sentences?
- Do any two overlap? Is anything the task needs not covered by any of them? How would a reader
  check that your set is complete, and that no part appears twice?
- Is there a smaller set that still covers everything? If you kept two subproblems apart, why?

## 2. Inputs, outputs and data flow

(Dimension: Specification of Inputs, Outputs and Data Flow.)

- For each subproblem: what goes in and what comes out, with names and types (and shapes, where
  there are arrays)?
- How does data flow between the subproblems? Say which output feeds which input, in an order
  someone could follow. A small diagram or numbered list is fine.
- Could someone implement one subproblem from your description alone, without seeing the others? What
  does each one do when its input is wrong or its result is not usable (for example, when it does not
  converge, or when a route returns a policy that is not allowed)?

## 3. Constraints, assumptions and the reason for the split

(Dimension: Constraints, Assumptions and Justification of the Split.)

- Which constraints bear on which subproblem (what it may use, what it may not, what it must hold the
  same as the others)?
- Which assumptions are you making, and for which subproblem does each matter?
- Why this split and not another? Name **one specific alternative split you considered and rejected**,
  and say why you rejected it.
- Which single assumption would hurt your approach most if it were wrong?
