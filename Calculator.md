**Note**: All metals (Refined, Reclaimed, and Scrap) will be rounded to the nearest hundredth. This will cause returns with rounded amounts. Example: `1.66` will be rounded to `1.67` <br>
You can work around this by subtracting .01, getting 1.66 <br>
Calculations in keys will be a function in the future.
# scrap()
Arguments: <br>
`amount` - [number] Insert the amount of metal <br>
**Response:** <br>
`weapons` - [number] Amount of weapons needed to make `amount` scrap <br>
`reclaimed` - [number] Amount of reclaimed that are able to be made from `amount` scrap <br>
`refined` - [number] Amount of refined that are able to be made from `amount` scrap

# reclaimed()
Arguments: <br>
`amount` - [number] Insert the amount of metal <br>
**Response:** <br>
`weapons` - [number] Amount of weapons needed to make `amount` reclaimed <br>
`scrap` - [number] Amount of scrap that are needed to make `amount` reclaimed <br>
`refined` - [number] Amount of refined that are able to be made from `amount` refined

# refined()
Arguments: <br>
`amount` - [number] Insert the amount of metal <br>
**Response:** <br>
`weapons` - [number] Amount of weapons needed to make `amount` refined <br>
`scrap` - [number] Amount of scrap that are needed to make `amount` refined <br>
`reclaimed` - [number] Amount of refined that are needed to make `amount` refined
