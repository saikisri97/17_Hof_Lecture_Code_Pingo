# Case data

The two CSVs contain purpose-built teaching data for one 08:00 dispatch wave. One pallet is one unit of vehicle capacity. All orders for a store travel together, and each store is served exactly once.

| File | Fields |
|---|---|
| stops.csv | stop identifies the depot or store. x_km and y_km define a grid coordinate. units is pallet quantity. opens and latest are inclusive unloading-start limits in minutes since 08:00. service is unloading time in minutes. outsource_eur is the all-in contractor quote for the store. |
| fleet.csv | vehicle identifies one available vehicle. capacity is measured in pallets. fixed_eur is charged for each dispatched vehicle. eur_per_km is the variable cost per driven kilometre. |

The travel distance is grid distance. Travel time is two minutes per kilometre. Each trip includes the return to depot by minute 155. Early arrivals can wait. Contractor prices assume that availability and on-time service are confirmed independently. The contractor has no shared capacity limit in this teaching model.
