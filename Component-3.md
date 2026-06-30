# Component 3 — Parking-Space Assignment

## Purpose

When a car gets dropped off, this is what decides where it goes. It finds a garage with room, puts the car on top of that garage's stack, and only turns a car away when the lot is actually full. It's also where the main rule lives — always leave one garage's worth of space free so cars can still be pulled out later.

## Data Storage and Maintenance

It works straight on the shared lot grid, with no separate copy. Each garage is a column and acts like a stack, so really the only thing that matters is how full each column is. I can find that by scanning a column for the lowest empty spot, or keep a small "height" number per garage if I want it faster. The restricted garage (the all-R column) never gets used for parking — that's the reserve Component 5 needs. The capacity rule, max cars = n × (m − 1), gets checked before any car goes in.

## Functionality

The main function takes a customer id and finds it a spot. It goes through the garages, skips the reserved one, and takes the first that still has an empty level. The car goes on the next free level above the current top of that stack, which keeps the column behaving like a stack, and the spot is set to Occupied with that id. Before it parks anything it checks the total against n × (m − 1); if the lot is already at the limit, the drop-off is refused instead of eating into the reserve. Since it's all just the grid, parking a car is really just writing a value into a cell.
