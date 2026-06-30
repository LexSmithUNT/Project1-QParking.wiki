# Component 5 — Reconfiguration After Pickup

## Purpose

This is the part that actually gets a buried car out. Because each garage is a stack, the car someone wants can have other cars sitting on top of it. This moves those out of the way — into the reserve garage or other empty spots — takes the wanted car out, and leaves the lot in a good state with the maneuvering room back. It's the trickiest of the rule-based components, and the whole reason the reserve garage exists.

## Data Storage and Maintenance

Like the others, it works on the shared grid, not a copy. It uses the restricted garage and any empty levels as temporary spots for the cars it lifts off the top. I can use a temporary stack or list to remember the order the cars came off so they go back the same way. If the id-to-position lookup from Component 4 is being used, this component has to keep it updated as cars move, or later lookups would be wrong.

## Functionality

Given where the car is and how many cars are on top of it, it pops those cars off one at a time and parks them in the reserve (and any other free spots), keeping their order. Once the wanted car is on top and clear, its cell is set back to Free and the car goes to the customer. Then it settles the moved cars into a valid spot — either back in their original garage or wherever they legally fit — and makes sure at least n spaces stay free so the next pickup still works. Each move is just clearing one cell and setting another, and the customer records and the position lookup are kept up to date as it goes.
