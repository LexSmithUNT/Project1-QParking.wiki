# Component 4 — Car Location

## Purpose

Before a car can be picked up, you have to know where it is. Given a customer id, this finds which garage and level the car is on, and how many cars are stacked on top of it — those are the ones that have to move first. What it hands back is what makes the pickup possible.

## Data Storage and Maintenance

It reads the shared lot grid. The simplest version just scans the grid for the cell whose id matches, which needs no extra storage at all. If the lot were big, I could keep a hash map from id to (garage, level) and update it whenever a car moves, so the search turns into a straight lookup. It's a trade-off: scanning keeps things simple, while the map costs a little bookkeeping but is faster. Either way the grid is still the real source of truth.

## Functionality

The lookup takes an id and gives back where that car is, or says it isn't parked. With the grid it just walks the columns and rows until the id matches; with the map it reads the spot directly. Once it knows where the car is, it counts the occupied cells above it in that same garage — those are the blockers. That count and the position go to Component 5 so it knows how much it has to move. This part doesn't change anything in the lot; it only looks and reports, which keeps finding the car separate from actually moving things.
