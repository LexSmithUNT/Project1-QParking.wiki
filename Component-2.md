# Component 2 — Sample Interaction Processing

## Purpose

Once the lot is initialized, the simulation has to actually *do* things. This component reads a script of customer interactions — ten in the sample, five pickups and five drop-offs — and carries each one out in order. It is the driver of the program, translating each line of the script into calls to the assignment, location, and reconfiguration components and triggering a status report afterward.

## Data Storage and Maintenance

Component 2 does not own a large structure of its own; it operates on the shared parking-lot grid and customer list created by Component 1. It reads the interaction file one line at a time, so only a single line of text is held at any moment. It does keep one small piece of state: a counter for the next customer id to assign, because a drop-off creates a brand-new customer who does not yet have an id. A parsed interaction can be represented as a simple record holding the command type (pickup or drop-off) and its fields, but it is short-lived and discarded once the command runs.

## Functionality

The driving function opens the interaction file and loops over its lines, inspecting the leading tag of each. A line of the form `D: name, phone, time` is a drop-off: the component registers a new customer (assigning the next id and storing the name, phone, and arrival time) and then calls Component 3 to choose a space and park the car. A line of the form `P: <customerID>` is a pickup: the component calls Component 4 to find where that customer's car is parked and then calls Component 5 to retrieve it. After each command, Component 6 reports the current status, and once the script is exhausted the final occupancy is written to the output file. Because the interaction file name is not part of the three-line configuration file, it is supplied separately — the simplest approach is a command-line argument. The "time" in a drop-off is the arrival time; departure is never recorded.
