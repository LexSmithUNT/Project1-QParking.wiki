# QParking — System Overview

QParking is a program that simulates running a valet parking lot. The catch is that you can't reach any car directly: cars are kept in m "stack" garages, each one holding up to n cars, and every garage works like a stack — the last car in is the first one you can get back out. If a car is buried under others, you have to pull the cars on top of it first, so the lot always keeps one whole garage's worth of empty space to shuffle cars around. That's why the most cars you can ever have parked at once is n × (m − 1), not n × m.

What the program actually does is register customers when they arrive, decide where to park each car, find a customer's car when they come back, and dig a car out when it's blocked. On top of that it reports how full the lot is and writes the lot out to a file.

## System diagram

<img width="1000" height="1000" alt="qparking-system-diagram" src="https://github.com/user-attachments/assets/860d1ab4-27a1-4ef2-95eb-5bac4a9956b0" />

## The components

There are six components. Component 1 reads the input files and sets up the starting state. Component 2 reads the list of customer actions and runs them, calling the other components when it needs to. Component 3 picks where a new car parks. Component 4 finds a parked car. Component 5 handles the actual pickup, moving any cars on top out of the way and taking out the one we want. Component 6 reports the lot's status and writes the output file.

*Right now only Component 1 is built — that's the milestone. The other five are designed here and will be coded for the final submission.*

## How they fit together

It all starts with Component 1 loading the config, the garage layout, and the customers into memory. From there Component 2 reads the interaction file line by line. A drop-off makes a new customer and sends the car to Component 3 to get parked. A pickup sends the id to Component 4 to find the car, then to Component 5 to clear the cars above it and pull it out. Component 6 can print the status after each step, and at the end it writes the final lot to a file. Everything runs off the same copy of the lot, so when one component changes it, the others see the change right away.

## The main data structures

The big one is the parking lot grid — a 2D table with a column for each garage and a row for each level. Every spot says whether it's empty, restricted (part of the reserved garage), or holding a car, and if it's holding one, whose car it is. Keeping it as a grid means it lines up with the CSV file, and each garage column can be treated as a stack. Customers are kept in a list (id, name, phone, arrival time), and a small Config holds m, n, and the two file names. A couple of the later components may also keep a quick lookup from a customer's id to where their car is, just to make finding it faster.

## Component pages

- [Component 1 — Configuration & Initialization](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-1)
- [Component 2 — Sample Interaction Processing](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-2)
- [Component 3 — Parking-Space Assignment](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-3)
- [Component 4 — Car Location](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-4)
- [Component 5 — Reconfiguration After Pickup](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-5)
- [Component 6 — Parking-Lot Status](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-6)
