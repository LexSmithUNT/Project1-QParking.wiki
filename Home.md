# QParking — System Overview

QParking is a simulation of a valet parking operation. Instead of an open lot where any space can be reached directly, cars are kept in a set of *m* "stack" garages, each holding up to *n* cars. Every garage behaves like a stack: the last car parked in a garage is the first one that can be driven out (LIFO). Because retrieving a car that is buried under others means temporarily moving the cars on top of it, the system always keeps one full garage's worth of space (n spaces) empty as room to maneuver. This is why the most cars that can ever be parked at once is n × (m − 1) rather than n × m.

The project simulates the things a real valet operation has to do: registering customers as they arrive, deciding where to put each car, finding a specific customer's car when they return, and shuffling cars around to free a buried one. On top of that it reports the status of the lot and writes the occupancy out to a file.

## System diagram

<img width="2041" height="1541" alt="qparking-system-diagram" src="https://github.com/user-attachments/assets/a09246e4-d75c-42eb-908f-dd68a8975324" />

*(Upload `qparking-system-diagram.png` to this wiki so the image displays.)*

## The major components

The system is divided into six components. **Component 1 – Configuration & Initialization** reads the three input files and builds the program's starting state in memory. **Component 2 – Interaction Processing** reads a script of customer actions and carries each one out, acting as the driver that calls the other components. **Component 3 – Parking-Space Assignment** decides which garage and level a newly arrived car goes into. **Component 4 – Car Location** finds where a given customer's car is currently parked. **Component 5 – Reconfiguration After Pickup** performs the retrieval, moving any cars stacked above the target into the reserved space and then removing the target. **Component 6 – Parking-Lot Status** answers questions about the lot — whether it is full and how many spaces remain — and produces the occupancy output file.

*Implementation status: Component 1 is implemented in the Milestone 1 code; Components 2–6 document the planned design for the final submission.*

## How the components work together

Everything starts with Component 1, which loads the configuration, the garage layout, and the customer list into shared data structures. From there, Component 2 reads the interaction file one line at a time. A drop-off line ("D") registers a new customer and hands the car to Component 3 for placement. A pickup line ("P") asks Component 4 to locate the customer's car and then hands the result to Component 5, which clears the cars above it and removes it. After each action, Component 6 can report the new status, and at the end it writes the final occupancy to a text file. All of the components read from and write to the same shared model of the lot, so a change made by one is immediately visible to the others.

## Major data structures

The central structure is the **parking-lot grid**, a two-dimensional table with one column per garage and one row per stack level. Each entry is a small `Cell` record noting whether the space is free, restricted (part of the reserved maneuvering garage), or occupied — and if occupied, which customer's id is parked there. Storing the lot this way mirrors the CSV input exactly and lets every component treat a garage as a stack by walking a single column. Customers are held in a **list of `Customer` records** (id, name, phone, and arrival time), and the parsed configuration lives in a small **`Config`** record holding *m*, *n*, and the two data-file names. Some later components also keep lightweight helpers — for example, a lookup from customer id to grid position to speed up car location.

## Component pages

- [Component 1 — Configuration & Initialization](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-1)
- [Component 2 — Sample Interaction Processing](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-2)
- [Component 3 — Parking-Space Assignment](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-3)
- [Component 4 — Car Location](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-4)
- [Component 5 — Reconfiguration After Pickup](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-5)
- [Component 6 — Parking-Lot Status](https://github.com/LexSmithUNT/Project1-QParking/wiki/Component-6)
