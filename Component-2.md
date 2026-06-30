# Component 2 — Sample Interaction Processing

## Purpose

Once the lot is set up, this is the part that makes things happen. It reads the list of customer actions — ten in the sample, five pickups and five drop-offs — and runs each one in order. It's basically the driver: it reads a line, works out what it is, and calls whichever component needs to do the work.

## Data Storage and Maintenance

This component doesn't really have a big structure of its own. It works on the same lot grid and customer list that Component 1 built. It only holds one line of the file at a time, plus a counter for the next customer id, since a drop-off creates a brand-new customer who doesn't have an id yet. A single parsed line can be kept in a small struct (what kind of command it is and its fields), but that gets thrown away as soon as the command runs.

## Functionality

The main loop opens the interaction file and goes through it line by line, checking the tag at the front of each one. If the line looks like `D: name, phone, time`, it's a drop-off, so it makes a new customer (next id, plus the name, phone, and arrival time) and calls Component 3 to park the car. If it looks like `P: <customerID>`, it's a pickup, so it calls Component 4 to find the car and then Component 5 to get it out. After each line, Component 6 prints the status, and after the last line the final lot gets written to the output file. The interaction file name isn't part of the 3-line config, so it comes in another way — the easiest is a command-line argument. The "time" in a drop-off is the arrival time; there's no departure time anywhere.
