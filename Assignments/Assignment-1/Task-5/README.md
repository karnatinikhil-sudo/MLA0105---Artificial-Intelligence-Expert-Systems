TASK 5: SCENARIO TESTING AND STRATEGY EVALUATION
Name        : Nikhil K
Register No : 192525307
Course      : MLA0105 - Artificial Intelligence and Expert Systems
Slot        : C

OBJECTIVE
Test a model-based hospital delivery agent in normal, obstacle and
urgent cases and evaluate its performance.

HOW TO RUN
  Requirements : Python 3.12.3, standard library only
  Command      : python3 test5.py

METHOD
  Cost         : distance + 100 x risk (uniform-cost search)
  Safety limit : link risk must not exceed 0.20
  Routine      : 0.8 m/s, deadline 180 s
  Urgent       : 1.2 m/s, deadline 90 s
  Energy       : distance x speed (model units)

RESULTS
  Case               Route      Time      Energy   Outcome
  TC1 Normal         W-A-E-L    81.2 s    52       on time
  TC2 Obstacle       W-A-B-L    118.8 s   76       replanned, on time
  TC3 Urgent         W-A-E-L    54.2 s    78       on time
  TC4 All closed     W-A        16.7 s    24       stopped, calls staff

LIMITATIONS
Small map and scripted faults. Moving people, sensor delay, battery
level and collisions are not simulated.

IMPROVEMENT
Include lift availability and crowd density in route selection, and
slow down near people.

ETHICS
Protect patient privacy: store minimal camera data, encrypt logs and
do not display patient names.

NOTE
Map values and the energy model are illustrative.
