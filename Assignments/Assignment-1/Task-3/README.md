TASK 3: AGENT STRATEGY SELECTION

Name: Nikhil K
Register No: 192525307
Course: MLA0105 - Artificial Intelligence and Expert Systems
Slot: C

a) Comparison of agent strategies

1. Simple reflex agent: acts only on the current percept using
condition-action rules. It is very fast but has no memory and
cannot plan. Example: stop when an obstacle is near.

2. Model-based reflex agent: keeps an internal state of the map
and faults, then applies rules. It handles hidden information but
does not plan towards a goal. Example: remember a closed corridor.

3. Goal-based agent: searches for actions that reach the goal. It
plans ahead but treats all successful routes as equally good.
Example: find a route to the laboratory.

4. Utility-based agent: gives each option a score and chooses the
best. It balances time, safety, energy and quality but needs more
computation. Example: choose the best safe route for a priority.

b) Selected strategy for routine delivery

A utility-based agent with a model of the world is selected, with
safety as a hard limit. A simple reflex agent cannot remember or
plan. A model-based reflex agent cannot weigh new combinations of
time, energy and risk. A goal-based agent reaches the destination
but cannot tell which successful route is better.

c) Decision traces (illustrative values)

Blocked corridor:
Detect blockage -> update map -> find another safe route -> choose
the highest utility. If none exists, stop and call staff.

Uncertain elevator:
Lift time is 3 min with probability 0.7, or 8 min with 0.3.
Expected time = 0.7 x 3 + 0.3 x 8 = 4.5 min. Corridor = 5 min.
Routine (10 min deadline): use the lift, as it is faster on average.
Urgent (6 min deadline): use the corridor, as it is certain to
arrive on time.

Urgent delivery request:
Receive request -> put it first if the current item can safely
wait -> raise the weight on time -> fast scores 0.80 and economy
0.67 -> choose fast within the safety limit -> notify staff of
the delay.

Reference
Russell, S. and Norvig, P. (2021). Artificial Intelligence: A
Modern Approach, 4th ed., Pearson. Chapter 2.
