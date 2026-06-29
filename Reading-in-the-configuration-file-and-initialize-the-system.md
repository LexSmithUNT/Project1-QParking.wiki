# Component 1 — Configuration & Initialization

## Purpose

This component brings the simulation to life. Before anything else can happen, the program needs to know how big the lot is, what is already parked in it, and who the existing customers are. Component 1 reads that information from the input files, stores it in memory, and produces the initial picture of the lot. It is the whole of the milestone submission and the foundation every other component builds on.

## Data Storage and Maintenance

Three structures are created here. The configuration is held in a `Config` record containing the number of garages (m), the capacity of each garage (n), and the names of the garage and customer files. The lot itself is stored in the `ParkingLot` class, whose core is a two-dimensional vector of `Cell` values — one column per garage and one row per level. A `Cell` pairs a `CellState` enumeration (Free, Restricted, or Occupied) with an integer customer id that is only meaningful when the space is occupied. The customer list is a `std::vector<Customer>`, where each record stores id, name, phone, and arrival time. The grid was chosen because it matches the CSV layout one-to-one and lets later components treat each garage column as a stack; the vector keeps customers in the order they were read, which makes the output predictable.

## Functionality

The work is split across functions that live outside `main`. `readConfig` opens the user-supplied configuration file, skips blank and comment lines, reads m and n from the first line, and takes the garage and customer file names from the next two lines. `loadGarage` opens the garage CSV and walks it line by line; each line is split on commas and every token is converted into a `Cell` — "-1" becomes Free, "R" becomes Restricted, and any other number becomes Occupied by that id. `loadCustomers` reads the customer CSV similarly, splitting each row into id, name, phone, and arrival and appending a `Customer`. Once all three are loaded, the lot's `printState` function writes the initial occupancy — the grid plus summary counts such as cars parked and spaces available — to both the screen and a text file. Input is read with `ifstream` and `getline`, comma-separated values are split with a `stringstream`, and the output is laid out in aligned columns for readability.