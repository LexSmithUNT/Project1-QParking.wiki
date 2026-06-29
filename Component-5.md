# Component 5 — Reconfiguration After Pickup

## Purpose

This is the component that actually gets a buried car out. Because each garage is a stack, a requested car can have other cars parked on top of it. Reconfiguration moves those blocking cars out of the way — into the reserved garage or other free space — removes the requested car, and leaves the lot in a valid state with the maneuvering space restored. It is the most involved of the rules-based components and the reason the reserve garage exists.

## Data Storage and Maintenance

Like the other operation components, reconfiguration works on the shared grid rather than a copy. It uses the restricted garage and any genuinely empty levels as temporary holding space for the cars it lifts off the target. A temporary stack or list can record the order in which blocking cars were removed so they can be replaced consistently. If Component 4's id-to-position index is in use, this component is responsible for updating it as cars change cells, so future lookups stay correct.

## Functionality

Given the target car's position and the number of cars above it, the function pops those blocking cars off the top of the garage one at a time and parks them temporarily in the reserved space (and any other free levels), preserving LIFO order. With the target now exposed at the top of its stack, its cell is set back to Free and the car is released to the customer. The component then settles the moved cars into a valid arrangement — either returning them to their original garage or leaving them in their new legal positions — always making sure at least n spaces remain free so the lot can still service the next retrieval. Each move is just a pair of cell updates (clear one cell, set another), and the customer records and any position index are kept in step as the moves happen.
