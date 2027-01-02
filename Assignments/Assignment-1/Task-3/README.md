TASK 3: AGENT STRATEGY SELECTION
Name        : Nikhil K
Register No : 192525307
Course      : MLA0105 - Artificial Intelligence and Expert Systems
Slot        : C

A) STRATEGY COMPARISON
  Simple reflex      : acts on the current percept only
  Model-based reflex : remembers the map and faults, uses rules
  Goal-based         : plans a route to the goal
  Utility-based      : ranks routes by time, energy and quality

B) SELECTED STRATEGY
  Utility-based agent with a world model. Safety is a hard limit.
  It compares trade-offs that the other strategies cannot.

C) DECISION TRACES
  Blocked corridor : mark blocked, replan; if no safe route,
                     stop and call staff
  Uncertain lift   : routine (10 min) uses the lift (4.5 min avg);
                     urgent (6 min) uses the corridor (5 min)
  Urgent request   : raise time weight; fast 0.80 beats economy
                     0.67, within the safety limit

NOTE
All values are illustrative worked examples.

REFERENCE
Russell, S. and Norvig, P. (2021). Artificial Intelligence: A Modern
Approach, 4th ed., Pearson. Chapter 2.
