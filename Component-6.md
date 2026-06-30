# Component 6 — Parking-Lot Status

## Purpose

This component answers the "how's the lot doing" questions and handles the program's output. It says whether the lot is full and how many spaces are left, and it prints out the whole lot. Component 1 uses it to show the starting state, and Component 2 uses it after each action and to write the final occupancy file the assignment asks for.

## Data Storage and Maintenance

It doesn't keep any data of its own — it works everything out from the shared grid whenever it's asked. Doing the counting in one place, instead of scattering counters around the program, means the numbers can't drift away from what's actually in the lot. The one thing it leans on is the rule max cars = n × (m − 1), which it uses to turn "cars parked" into "spaces left."

## Functionality

There are a few small functions. One counts the occupied cells by scanning the grid, one subtracts that from n × (m − 1) to get the spaces left, and one compares the two to say whether it's full. The print function goes row by row and writes each spot — "-1" for free, "R" for restricted, or the customer id — in lined-up columns, with a summary line of the counts on top. Because it writes to a regular output stream, the same function handles both the screen and the file: Component 1 calls it once for the starting state, and Component 2 calls it after the interactions to make the final occupancy file.
