TASK 4: PROBLEM-SOLVING AGENT FORMULATION
Name        : Nikhil K
Register No : 192525307
Course      : MLA0105 - Artificial Intelligence and Expert Systems
Slot        : C

OBJECTIVE
Deliver a blood sample from the ward (W) to the laboratory (L)
within 180 s, replanning when a route becomes unavailable.

A) PROBLEM FORMULATION
  Initial state    : robot at W, sample loaded, time 0
  State            : location, time elapsed, usable connections
  Actions          : move to a connected location, or stop and
                     call staff
  Transition model : moving updates location and time; a detected
                     fault removes that connection
  Goal test        : location = L (on time if at most 180 s)
  Path cost        : sum of time + 100 x risk
  Safety limit     : connections with risk above 0.20 are rejected

B) AGENT ARCHITECTURE
  Sensors -> Percepts -> State update -> Goal formulation
  -> Problem formulation -> A* search -> Action -> Actuators
  A detected change triggers replanning.

C) HOW TO RUN
  Requirements : Python 3.12.3, standard library only
  Command      : python3 agent.py
  Method       : plan with A*, take one step, check for faults,
                 then replan

TEST RESULTS
  Case                          Route taken      Outcome
  Normal                        W-A-E-L          65 s, on time
  Elevator fails                W-A-B-L          95 s, on time
  Elevator and A-B fail         W-A-W-B-L        140 s, on time
  Elevator and B-L fail         W-A, then stop   calls staff

LIMITATIONS
Small map and scripted faults. Times and risk values are assumed.
Battery use and moving people are not modelled.

REFERENCE
Russell, S. and Norvig, P. (2021). Artificial Intelligence: A Modern
Approach, 4th ed., Pearson.
