# Component 4 — Car Location

## Purpose

Before a car can be retrieved, the system has to know exactly where it is. Given a customer id from a pickup request, this component finds which garage and which level that customer's car occupies, and it also determines how many cars are stacked on top of it — the cars that will have to be moved out of the way. Its result is what makes retrieval possible.

## Data Storage and Maintenance

Location reads the shared parking-lot grid. The simplest implementation scans the grid for the cell whose stored id matches the request, which needs no extra storage at all. For larger lots the component can maintain an auxiliary index — a hash map from customer id to a (garage, level) pair — updated whenever a car is parked or moved, turning the search into a direct lookup. The trade-off is straightforward: the scan keeps the data model minimal, while the map trades a little bookkeeping for much faster lookups. Either way the authoritative data remains the grid.

## Functionality

The lookup function receives a customer id and returns the position of that car, or an indication that the id is not parked. Using the grid, it walks the columns and rows until it finds the matching id; using the index, it reads the position straight from the map. Once the position is known, the component counts the occupied cells above the target within the same garage column — these are the blocking cars. That count, together with the position, is handed to Component 5 so it knows how much shuffling the retrieval will require. The component changes nothing in the lot itself; it only reads and reports, which keeps the "find" step cleanly separated from the "move" step.
