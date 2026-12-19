# JalSetu

**Team Pinnacle** built JalSetu to help municipal teams investigate water losses and residents report supply problems. The prototype models 36 blocks in a pilot area of Butibori, Maharashtra.

## Run the demo

Open `index.html` in a modern browser. No build step, account or API key is required. For a local web server, run `python -m http.server 8000` in the project folder and open [localhost:8000](http://localhost:8000).

## Try it

1. Open **Water grid** in the municipal view. Select **B24**, a block with 600 residents.
2. Trace the supply route and select a pipe section to compare inflow, downstream flow, local use and pressure.
3. Choose **Simulate leak** to see the warning. Use **Back to block** to review the block totals.
4. Switch to **Citizen** to check the water schedule, report an issue or join a community cleanliness drive.
5. Use **Reset demonstration** to restore the sample data.

## Reading the grid

Each block measures 250 m × 250 m. The number identifies its position from 01 to 36, reading left to right across each row. The letter indicates population density.

| Code | Density | Residents per block |
| --- | --- | ---: |
| A | High | Over 1,000 |
| B | Medium | 300–1,000 |
| C | Low | Under 300 |

## How alerts work

The demo flags a block when more than 15% of its incoming water is unaccounted for or when pressure falls below 1.5 bar. For each pipe section, it subtracts downstream outflow, local use and the change in storage from incoming volume.

A warning calls for inspection. Meter errors and changes in storage can also explain discrepancies. The six-factor JMLDA risk model is a proposed extension.

## Technology and data

The app uses HTML, CSS, JavaScript and SVG. Reports and changes stay in the current browser's local storage. The demo does not send complaints to a municipal service.

The grid, pipes, sensor readings and alerts are simulated. Street data comes from [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via OpenStreetMap and the Overpass API. The street map requires internet access. When road data is unavailable, the demo generates a schematic pipe layout.
