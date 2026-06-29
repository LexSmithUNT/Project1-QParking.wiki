# Component 6 — Parking-Lot Status

## Purpose

This component answers questions about the state of the lot and is responsible for the program's visible output. It reports whether the lot is full and how many spaces are still available, and it renders the occupancy of every garage. Component 1 uses it to print the initial state, and Component 2 uses it after each interaction and to write the final occupancy file required by the assignment.

## Data Storage and Maintenance

Status keeps no data of its own — every figure it reports is derived on demand from the shared parking-lot grid. Keeping these calculations in one place, rather than scattering counters throughout the program, means the reported numbers can never drift out of sync with the actual contents of the lot. The only constant it relies on is the capacity rule, max cars = n × (m − 1), which it uses to translate raw occupancy into "spaces available."

## Functionality

A small family of functions does the work. One counts the occupied cells by scanning the grid; another subtracts that count from n × (m − 1) to report the spaces still available; another compares the two to answer whether the lot is full. The rendering function walks the grid row by row and prints each cell — "-1" for free, "R" for restricted, or the customer id for an occupied space — in aligned columns, preceded by a summary line of the counts. Because it writes to a generic output stream, the same function serves both the on-screen display and the text file: Component 1 calls it once for the initial state, and Component 2 calls it after the interactions to produce the final occupancy file.
