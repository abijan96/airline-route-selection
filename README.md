# Airline route selection

Which US domestic routes should a new airline launch? A case study over one quarter of flights, tickets and airport data, with given cost and revenue rules.

## The questions

1. The 10 busiest round-trip routes (cancelled flights excluded)
2. The 10 most profitable round-trip routes, with revenue, cost and their components
3. Five routes to invest in, on criteria of my choosing
4. How many round trips each of the five needs to break even on the $90M aircraft
5. KPIs to track once the routes are flying

## What I found

- Busiest route: LAX-SFO, with 4,170 round-trip flights in the quarter.
- Most profitable route before the aircraft cost: ATL-CLT, with $65.3M of profit on 1,538 round trips.
- Five routes to invest in, ranked by unit margin among routes flown both ways and at least 80% on time in each direction: PSG-WRG, CLT-GSP, DCA-PHL, CLT-TRI and PHL-SCE.
- Payback on the $90M aircraft takes from 1,152 round trips (CLT-GSP) to 2,562 (PSG-WRG).

## Approach

- Cleaned the three datasets: mixed types, bad fares, missing values, and tickets that are not round trips
- Paired the two directions of each route into one round-trip route
- Built revenue per flight from tickets and bag fees, and cost from fuel, depreciation, airport fees and delay penalties
- Ranked candidate routes on unit margin (revenue per seat-mile minus cost per seat-mile), on-time reliability (at least 80% in both directions) and volume
- Calculated break-even round trips for the recommended routes

The notebook keeps every step, its outputs and the charts. A field glossary at the end gives each derived metric and its formula.

## Run it

```
pip install pandas numpy matplotlib seaborn
# put Flights.csv, Tickets.csv and Airport_Codes.csv in ./data
jupyter notebook airline_route_analysis.ipynb
```

## Data

The data belongs to the company that provided it and is not included. The notebook runs against it unchanged.

Tools: Python (pandas, NumPy, matplotlib, seaborn), Jupyter.

## Licence

The code is under the MIT licence (see LICENSE). The licence covers the code only, not the data.
