INTELLIGENT DELIVERY AGENT FOR AN EMERGENCY HOSPITAL
Name        : Nikhil K
Register No : 192525307
Course      : MLA0105 - Artificial Intelligence and Expert Systems
Slot        : C

OVERVIEW
An autonomous robot delivers medicines, laboratory samples and
emergency supplies. It must meet deadlines, stay safe and respond
to changing conditions.

TASK 1: AGENT SPECIFICATION
Problem: navigation and delivery under uncertainty. An agent suits
it because the robot must repeatedly perceive, decide and act.
PEAS:
  Performance : safety, timeliness, correct recipient, item
                condition, energy use, little disturbance
  Environment : corridors, wards, lab, elevators, doors, people,
                other robots
  Actuators   : motors, brakes, lock, speaker, lights, display,
                wireless transmitter
  Sensors     : LiDAR, camera, ultrasonic, bumper, encoders, IMU,
                RFID/barcode reader, battery monitor, network
A rational action is the best expected choice given what is known.
A successful action is one that happens to turn out well.

TASK 2: ENVIRONMENT ANALYSIS
  Partially observable, stochastic, sequential, dynamic,
  continuous, multi-agent
Uncertainty and delayed percepts call for a belief state, prediction
and larger safety margins.
Trade-offs: time vs safety, and time vs energy. Safety is a hard
limit and is never traded for speed.

TASK 3: AGENT STRATEGY SELECTION
  Simple reflex      : fast, but uses only the current percept
  Model-based reflex : remembers the map and faults, but has no
                       explicit goal
  Goal-based         : plans to the destination, but does not rank
                       how good different routes are
  Utility-based      : weighs time, safety, energy and service
Selected: model-based, utility-based agent. It handles routine
delivery better than a simple reflex or goal-based agent because it
remembers faults and compares safe routes.
Decision traces:
  Blocked corridor : update map -> reject blocked link -> replan;
                     if no safe route, stop and call staff
  Uncertain lift   : lift route averages 4.5 min with 70% chance of
                     meeting a 6 min deadline; corridor takes 5 min
                     with 100% -> choose corridor if urgent
  Urgent request   : raise the weight on time; fast option scores
                     0.80 vs economy 0.67 -> go fast, within the
                     safety limit

TASK 4: PROBLEM FORMULATION
  Initial state : robot at ward W with sample, time 0
  State         : location, time, usable connections
  Actions       : move, stop, call staff
  Goal test     : robot at laboratory L (deadline 180 s)
  Path cost     : time + 100 x risk
  Algorithm     : A* search with replanning
Run: python3 agent.py   (Python 3.12.3, standard library only)
Results:
  Normal                      : 65 s
  Elevator fails              : 95 s
  Elevator and corridor fail  : 140 s
  All routes closed           : stops and calls staff

LIMITATIONS
Small map, scripted faults and assumed values. Battery use and
moving people are not modelled in the code.

REFERENCE
Russell, S. and Norvig, P. (2021). Artificial Intelligence: A Modern
Approach, 4th ed., Pearson.
