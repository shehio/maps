# NYC CitiBikes Data Analysis

Analysis of Citi Bike trip data (Jersey City subset, January 2025), featuring terminal analytics and interactive map visualizations.

## Features

- **Trip Analytics**: Trip counts, duration statistics, membership breakdown, bike type usage, and hourly/daily temporal patterns
- **Station Analysis**: Most popular start/end stations and most popular station-to-station routes
- **H3 Hexagon Density Maps**: Interactive Folium maps showing trip start and end location density using Uber's H3 hexagonal grid
- **Longest Route Visualization**: Finds the longest trip in the dataset and renders the actual cycling route (via the public OSRM routing API) on an interactive map

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/shehio/maps.git
   cd maps
   ```

2. Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Data: `data/JC-202501-citibike-tripdata.csv` is included in the repo. To analyze a different month, download a CSV from the [official Citi Bike trip data index](https://s3.amazonaws.com/tripdata/index.html), place it in `data/`, and update the filename in `src/main.py`.

## Usage

1. Run the main analysis script:
   ```bash
   python src/main.py
   ```
   Analysis results print to the terminal; maps are written to `output/`.

2. View the generated visualizations by opening them in a browser (they are self-contained HTML files):
   - `output/citibike_start_locations.html`: H3 hexagon density map of trip start locations
   - `output/citibike_end_locations.html`: H3 hexagon density map of trip end locations
   - `output/longest_route.html`: The longest trip's cycling route with start/end markers

   Alternatively, serve them locally:
   ```bash
   python -m http.server -d output 8000
   ```

## Project Structure

```
maps/
├── data/
│   └── JC-202501-citibike-tripdata.csv
├── output/                          # Generated visualizations
│   ├── citibike_start_locations.html
│   ├── citibike_end_locations.html
│   └── longest_route.html
├── src/
│   ├── analyzers/
│   │   ├── base_analyzer.py         # Abstract base class
│   │   ├── trip_analyzer.py         # Trip stats, membership, temporal patterns
│   │   ├── city_analyzer.py         # Top start/end stations
│   │   ├── spatial_analyzer.py      # Most popular routes
│   │   └── route_analyzer.py        # Longest route analysis + map
│   ├── visualizers/
│   │   └── h3_visualizer.py         # H3 hexagon density maps
│   ├── data_loader.py               # CSV loading and preprocessing
│   └── main.py                      # Entry point
├── requirements.txt
└── README.md
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
