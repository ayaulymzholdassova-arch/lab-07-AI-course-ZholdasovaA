# JUSTIFICATION — which route, and why
# Lab 07 — Route Justification

## 1. Recommended Route

I recommend **Value Iteration** for a shop manager who knows the demand probabilities, costs and inventory rules.

In the lecture shop, Value Iteration achieved an optimal score of **8,460.2 tenge** with 25,476 backups and 0 days of environment experience. It took only 0.02 seconds per run.

The order-up-to sweep also achieved 8,460.2 tenge, but required 33,000 environment steps. Q-learning achieved an average score of 8,421.0 tenge, with an average regret of 39.2.

Therefore, when the model is known, Value Iteration is the most efficient choice.

## 2. What Changed with a Delivery Fee?

I selected a fixed delivery fee of **400 tenge** because it created the largest difference between the order-up-to rule and the optimal policy.

At this fee:
- Value Iteration score: 4,568.7 tenge.
- Order-up-to sweep score: 1,704.2 tenge.
- Order-up-to regret: 2,864.5 tenge.
- Q-learning average score: 4,536.9 tenge.
- Q-learning average regret: 31.8.

Value Iteration changed its policy to ordering up to 7 units when stock is 1 or less. The sweep still selected level 4.

This shows that a simple fixed order-up-to level may not work well when delivery fees are high.

## 3. Same-Day Budget Comparison

I compared Q-learning and the sweep using the same number of available days.

Q-learning had lower mean regret at every tested budget:

| Days | Q-learning mean regret | Sweep mean regret |
|---:|---:|---:|
| 1,000 | 408.8 | 2,940.3 |
| 3,000 | 110.4 | 2,940.3 |
| 10,000 | 144.2 | 2,889.6 |
| 30,000 | 30.8 | 2,864.5 |
| 100,000 | 31.8 | 2,864.5 |

At 30,000 days, Q-learning achieved a mean regret of only 30.8, compared with 2,864.5 for the sweep.

The results show that Q-learning can learn a much better policy than the simple sweep when the delivery fee is high.

## 4. When Would My Choice Change?

I would choose Q-learning when the shop's demand model is unknown but the manager can collect enough daily experience.

I would choose the order-up-to sweep when the manager needs a simple method and delivery costs are low. In the lecture shop, it achieved the same score as Value Iteration.

Value Iteration is preferable when the transition model is known and reliable. However, if the model is inaccurate or unavailable, Q-learning may be more practical.

## 5. Limitations

The experiment uses synthetic demand probabilities and a fixed set of shop parameters. Real demand may change over time.

The results also depend on the selected random seeds, learning rate, exploration rate and number of training days.

Therefore, these results should not be treated as a guarantee of performance in a real shop.

## 6. AI Use Declaration

I used Claude AI to help understand the assignment, explain the algorithms, debug. I ran the notebook, checked the test results and used my own experiment outputs in this report. I reviewed and approved the final submission.

Two rules for the whole document:

- **Every number you quote must be one your own notebook printed** (it is also in your `results.json`).
  Give the shop, the fee, the number of seeds and the number of days it comes from.
- **Argue from the measurements and from the principles underneath them together.** A number with no
  reason behind it, or a reason with no number, is half an argument.

The guiding questions are prompts, not a form.

## 1. What was held identical

(Dimension: Correct Application of the Candidate Strategies.)

- Which parts of the three routes did you write, and which were supplied? Did your checks
  (`check_bellman_backup`, `check_q_learning`) pass, and what do they test and not test?
- What was the same for all three routes: the shop, γ, the scoring rule, the seeds? Where in the notebook can
  a reader see it? Was anything *not* the same (for example the days each route used)? Say so.

## 2. Why each route behaves as it does

(Dimension: Grounding in Computational Principles.)

- For each route, name the principle underneath it, and say how that principle explains something your
  run showed. Connect them: what did the principle lead you to expect, and did the run confirm it?
- For each route, say where it stops applying: a situation in which the principle no longer holds, or
  the route can no longer be used, and what you would expect to see there.

## 3. What was measured

(Dimension: Empirical Evidence for the Choice.)

- State your measurements under the conditions they were taken in: the scoring rule, the seeds, the
  budgets, the fee, the step size and ε. Could someone reproduce them from your code?
- Quote the numbers, with their spread across seeds. Why did you choose the fee you chose in Part 4?
- Why is regret, not the score, what you compared? Why the same seeds for every route?

## 4. The choice, and what would reverse it

(Dimension: Defence of the Selected Solution.)

- Which route do you recommend, and for **which shop manager**? Say what that manager knows (the
  transition table, or only the days that have passed?) and what one day of experience costs them.
- Against which specific alternatives did your choice win, and by how much? Weigh accuracy against cost.
- What would change your recommendation: the budget in days, what is known about the shop, a delivery
  fee, the time you have? State the conditions under which another route should be chosen.

## 5. What this comparison cannot settle

(Dimension: Limits and Sensitivity of the Conclusion.)

- What do your numbers *not* show: how many seeds, how many shops, which settings of the learner you did
  not vary? Which of your differences are smaller than the spread between seeds?
- How uncertain is the ranking, and what would you run next to make it more reliable? Say how this
  tempers the claim you made in section 4.

## 6. AI-use declaration

Half a page: which AI tools you used in this assignment and for what. If you used none, say so. The rules
are on the course's AI use policy page in Canvas.
