# Component 3 — Parking-Space Assignment

## Purpose

When a car is dropped off, something has to decide where it goes. This component implements the parking rules: it picks a garage that has room, places the car on top of that garage's stack, and refuses the car only when the lot has reached its working capacity. It enforces the central constraint of QParking — that one garage's worth of space is always left free — so cars can still be retrieved later.

## Data Storage and Maintenance

Assignment works directly on the shared parking-lot grid rather than duplicating it. Each garage is a column of the grid and behaves as a LIFO stack, so the only state that matters is how full each column currently is. That can be found by scanning a column for its lowest empty level, or tracked explicitly with a small per-garage "height" array for speed. The restricted garage (the column marked entirely with R) is never used for ordinary parking; it is the reserved space that Component 5 depends on. The capacity rule is encoded once, as max cars = n × (m − 1), and checked before every placement.

## Functionality

The core function takes a customer id and finds a home for the car. It iterates over the garages, skipping the reserved one, and selects the first that still has an empty level. Within that garage the car is placed at the next free level above the current top of the stack, which keeps the column a proper stack. The chosen cell is set to Occupied with the customer's id, and if a height array is kept it is incremented. Before placing anything, the function compares the total occupied count against n × (m − 1); if the lot is already at that limit the drop-off is rejected and reported rather than overfilling the reserve. Because the data is just the grid, "parking" a car is simply writing a new value into a cell, which keeps the operation fast and easy to reason about.
