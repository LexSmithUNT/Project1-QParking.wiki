# QParking — System Overview

QParking is a simulation of a valet parking operation. Instead of an open lot where any space can be reached directly, cars are kept in a set of *m* "stack" garages, each holding up to *n* cars. Every garage behaves like a stack: the last car parked in a garage is the first one that can be driven out (LIFO). Because retrieving a car that is buried under others means temporarily moving the cars on top of it, the system always keeps one full garage's worth of space (n spaces) empty as room to maneuver. This is why the most cars that can ever be parked at once is n × (m − 1) rather than n × m.

The project simulates the things a real valet operation has to do: registering customers as they arrive, deciding where to put each car, finding a specific customer's car when they return, and shuffling cars around to free a buried one. On top of that it reports the status of the lot and writes the occupancy out to a file.

## System diagram

![<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 980 740" font-family="Segoe UI, Arial, sans-serif">
  <defs>
    <marker id="arrow" markerWidth="10" markerHeight="8" refX="8" refY="3" orient="auto"><path d="M0,0 L8,3 L0,6 z" fill="#5b6b80"/></marker>
    <marker id="arrowS" markerWidth="10" markerHeight="8" refX="0" refY="3" orient="auto"><path d="M8,0 L0,3 L8,6 z" fill="#5b6b80"/></marker>
  </defs>
  <rect x="0" y="0" width="980" height="740" fill="#ffffff"/>
  <text x="490" y="34" text-anchor="middle" font-size="22" font-weight="bold" fill="#233044">QParking — System Architecture</text>
  <text x="490" y="55" text-anchor="middle" font-size="12" fill="#5b6b80">Data flow across the six components and the shared in-memory state</text>

  <!-- Shared State hub -->
  <rect x="560" y="78" width="380" height="470" rx="10" fill="#fff3d6" stroke="#e0ad4d" stroke-width="1.5"/>
  <text x="750" y="104" text-anchor="middle" font-size="15" font-weight="bold" fill="#233044">Shared State (in memory)</text>
  <rect x="578" y="116" width="344" height="150" rx="6" fill="#fffaf0" stroke="#e6c27a"/>
  <text x="592" y="138" font-size="12.5" font-weight="bold" fill="#233044">Parking Lot (the grid)</text>
  <text x="592" y="158" font-size="11.5" fill="#3a4658">m × n grid of Cell values</text>
  <text x="592" y="176" font-size="11.5" fill="#3a4658">one column per garage, one row per level</text>
  <text x="592" y="200" font-size="11.5" fill="#3a4658">Cell = {Free, Restricted, Occupied}</text>
  <text x="592" y="217" font-size="11.5" fill="#3a4658">         + customer id</text>
  <text x="592" y="243" font-size="11.5" fill="#3a4658">each garage column = a LIFO stack</text>
  <rect x="578" y="280" width="344" height="86" rx="6" fill="#fffaf0" stroke="#e6c27a"/>
  <text x="592" y="302" font-size="12.5" font-weight="bold" fill="#233044">Customer list</text>
  <text x="592" y="322" font-size="11.5" fill="#3a4658">vector&lt;Customer&gt;</text>
  <text x="592" y="342" font-size="11.5" fill="#3a4658">id, name, phone, arrival</text>
  <rect x="578" y="380" width="344" height="92" rx="6" fill="#fffaf0" stroke="#e6c27a"/>
  <text x="592" y="402" font-size="12.5" font-weight="bold" fill="#233044">Config</text>
  <text x="592" y="422" font-size="11.5" fill="#3a4658">m, n, garage file, customer file</text>
  <text x="592" y="444" font-size="11.5" fill="#3a4658">reserve keeps n free →</text>
  <text x="592" y="462" font-size="11.5" fill="#3a4658">max cars = n × (m − 1)</text>
  <text x="750" y="512" text-anchor="middle" font-size="11" font-style="italic" fill="#8a6d2f">All components read and update this state.</text>

  <!-- Inputs + Component 1 -->
  <rect x="40" y="78" width="440" height="46" rx="6" fill="#e8eef5" stroke="#9bb0c9"/>
  <text x="260" y="99" text-anchor="middle" font-size="13" font-weight="bold" fill="#233044">Initial data files</text>
  <text x="260" y="116" text-anchor="middle" font-size="11" fill="#3a4658">config.txt · garage.csv · customers.csv</text>
  <rect x="40" y="150" width="440" height="58" rx="8" fill="#d7f0db" stroke="#5fae6e" stroke-width="1.5"/>
  <text x="260" y="174" text-anchor="middle" font-size="14" font-weight="bold" fill="#233044">1 — Configuration &amp; Initialization</text>
  <text x="260" y="193" text-anchor="middle" font-size="11" fill="#3a4658">reads the files and builds the starting state</text>
  <line x1="260" y1="124" x2="260" y2="149" stroke="#5b6b80" stroke-width="1.5" marker-end="url(#arrow)"/>
  <line x1="481" y1="178" x2="559" y2="152" stroke="#5b6b80" stroke-width="1.5" marker-end="url(#arrow)"/>
  <text x="500" y="160" font-size="10" fill="#5b6b80">builds</text>

  <!-- Interactions + Component 2 -->
  <rect x="40" y="250" width="440" height="40" rx="6" fill="#e8eef5" stroke="#9bb0c9"/>
  <text x="260" y="275" text-anchor="middle" font-size="12" fill="#3a4658">interactions.txt  (P / D commands)</text>
  <rect x="40" y="312" width="440" height="58" rx="8" fill="#dbe9ff" stroke="#6f9be0" stroke-width="1.5"/>
  <text x="260" y="336" text-anchor="middle" font-size="14" font-weight="bold" fill="#233044">2 — Interaction Processing</text>
  <text x="260" y="355" text-anchor="middle" font-size="11" fill="#3a4658">reads each line and drives the operations</text>
  <line x1="260" y1="290" x2="260" y2="311" stroke="#5b6b80" stroke-width="1.5" marker-end="url(#arrow)"/>

  <!-- Operations group -->
  <rect x="40" y="392" width="440" height="180" rx="8" fill="#f4f7fc" stroke="#c2d2ea"/>
  <text x="260" y="410" text-anchor="middle" font-size="12" fill="#5b6b80">Parking operations (run by Component 2)</text>
  <rect x="58" y="420" width="404" height="40" rx="6" fill="#dbe9ff" stroke="#6f9be0"/>
  <text x="260" y="444" text-anchor="middle" font-size="12" fill="#233044">3 — Parking-Space Assignment   ·   on D (drop-off)</text>
  <rect x="58" y="468" width="404" height="40" rx="6" fill="#dbe9ff" stroke="#6f9be0"/>
  <text x="260" y="492" text-anchor="middle" font-size="12" fill="#233044">4 — Car Location   ·   on P (pickup)</text>
  <rect x="58" y="516" width="404" height="40" rx="6" fill="#dbe9ff" stroke="#6f9be0"/>
  <text x="260" y="540" text-anchor="middle" font-size="12" fill="#233044">5 — Reconfiguration After Pickup</text>
  <line x1="260" y1="508" x2="260" y2="515" stroke="#5b6b80" stroke-width="1.5" marker-end="url(#arrow)"/>
  <line x1="260" y1="370" x2="260" y2="391" stroke="#5b6b80" stroke-width="1.5" marker-end="url(#arrow)"/>
  <text x="300" y="385" font-size="10" fill="#5b6b80">executes P / D</text>

  <!-- read/update arrows between operations and hub -->
  <line x1="481" y1="440" x2="559" y2="440" stroke="#5b6b80" stroke-width="1.5" marker-end="url(#arrow)" marker-start="url(#arrowS)"/>
  <text x="500" y="433" font-size="10" fill="#5b6b80">read / update</text>
  <line x1="481" y1="534" x2="559" y2="500" stroke="#5b6b80" stroke-width="1.5" marker-end="url(#arrow)" marker-start="url(#arrowS)"/>

  <!-- Component 6 + output -->
  <rect x="40" y="596" width="440" height="52" rx="8" fill="#dbe9ff" stroke="#6f9be0" stroke-width="1.5"/>
  <text x="260" y="618" text-anchor="middle" font-size="14" font-weight="bold" fill="#233044">6 — Status &amp; Output</text>
  <text x="260" y="636" text-anchor="middle" font-size="11" fill="#3a4658">full? spaces available? renders occupancy</text>
  <line x1="559" y1="540" x2="481" y2="612" stroke="#5b6b80" stroke-width="1.5" marker-end="url(#arrow)"/>
  <text x="498" y="585" font-size="10" fill="#5b6b80">read</text>
  <rect x="40" y="672" width="440" height="42" rx="6" fill="#e8eef5" stroke="#9bb0c9"/>
  <text x="260" y="697" text-anchor="middle" font-size="12" fill="#3a4658">Occupancy output file (.txt)</text>
  <line x1="260" y1="648" x2="260" y2="671" stroke="#5b6b80" stroke-width="1.5" marker-end="url(#arrow)"/>

  <!-- Legend -->
  <rect x="560" y="596" width="380" height="118" rx="8" fill="#fbfcfe" stroke="#d3deee"/>
  <text x="576" y="617" font-size="12" font-weight="bold" fill="#233044">Legend</text>
  <rect x="576" y="627" width="16" height="12" fill="#d7f0db" stroke="#5fae6e"/>
  <text x="600" y="637" font-size="11" fill="#3a4658">Implemented for Milestone 1 (Component 1)</text>
  <rect x="576" y="647" width="16" height="12" fill="#dbe9ff" stroke="#6f9be0"/>
  <text x="600" y="657" font-size="11" fill="#3a4658">Designed for the final submission</text>
  <rect x="576" y="667" width="16" height="12" fill="#fff3d6" stroke="#e0ad4d"/>
  <text x="600" y="677" font-size="11" fill="#3a4658">Shared in-memory state</text>
  <text x="576" y="700" font-size="11" fill="#3a4658">→ arrows show the direction of data flow</text>
</svg>
](url)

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
