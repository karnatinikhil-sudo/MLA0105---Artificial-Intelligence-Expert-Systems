TASK 2: ENVIRONMENT AND RATIONALITY ANALYSIS
Name        : Nikhil K
Register No : 192525307
Course      : MLA0105 - Artificial Intelligence and Expert Systems
Slot        : C

SCENARIO
An autonomous hospital robot delivers medicines, laboratory samples
and emergency supplies in corridors shared with people, elevators
and other robots.

A) ENVIRONMENT CLASSIFICATION
  Partially observable : sensors cannot see around corners
  Stochastic           : the same action can have different outcomes
  Sequential           : each decision affects later ones
  Dynamic              : surroundings change while the robot decides
  Continuous           : position, speed and time vary smoothly
  Multi-agent          : people and other robots act independently

B) RATIONAL DECISION-MAKING
  Uncertainty   : compare expected time and chance of meeting the
                  deadline. The lift route averages 4.5 min (70% on
                  time); the corridor takes 5 min (100% on time).
  Delayed data  : with a 0.5 s delay, the gap to an approaching
                  person can shrink by 1.3 m before it is seen.
  Other agents  : predict movement, give way to patients, and wait
                  when movement cannot be predicted safely.

C) TRADE-OFFS
  1. Time vs safety : unsafe actions are rejected before scoring.
  2. Time vs energy : economy wins for routine delivery (0.78 vs
                      0.65); fast wins for urgent (0.80 vs 0.67).
  Score = w(T)*T + w(E)*E + w(Q)*Q
  T = timeliness, E = energy saving, Q = service quality

CONCLUSION
A model-based, utility-based agent suits this environment.

NOTE
All probabilities, speeds, weights and scores are assumed examples.

REFERENCE
Russell, S. and Norvig, P. (2021). Artificial Intelligence: A Modern
Approach, 4th ed., Pearson. Chapter 2.
