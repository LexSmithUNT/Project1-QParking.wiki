# Component 1 — Configuration & Initialization

## Purpose

This is the part that gets everything ready before the simulation can run. It reads the three input files, stores what it finds, and prints the starting state of the lot. It's the only component built for the milestone, and everything else depends on the data it sets up.

## Data Storage and Maintenance

I use three things here. A Config struct holds the number of garages (m), the capacity of each garage (n), and the names of the garage and customer files. The lot is a ParkingLot class built around a 2D vector of Cell — one column per garage, one row per level. A Cell just holds a state (Free, Restricted, or Occupied) and a customer id that only matters when the spot is occupied. The customers go into a vector of Customer (id, name, phone, arrival). I went with the grid because it matches the CSV layout directly and lets me treat each garage as a stack later, and the vector keeps customers in the order they were read so the output stays consistent.

## Functionality

The work is split into a few functions outside main. readConfig opens the config file the user gives it, skips blank and comment lines, grabs m and n off the first line, and reads the garage and customer file names off the next two. loadGarage opens the garage CSV and goes line by line, splitting on commas and turning each token into a Cell: "-1" is free, "R" is restricted, and any other number means that customer is parked there. loadCustomers does the same kind of thing for the customer CSV, pulling id, name, phone, and arrival out of each row. Once it's all loaded, printState writes the starting lot — the grid plus a few counts — to the screen and to a text file. Files are read with ifstream and getline, commas are split with a stringstream, and the output is lined up in columns so it's easy to read.
