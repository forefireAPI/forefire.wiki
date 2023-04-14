ForeFire takes 3 input files to run:
1. **fuels**
   * defines classes of fuels and their parameters
2. **landscape (NetCDF)**
   * data on elevation, wind and fuel in the region of interest
3. **ForeFire file**
   * simulation commands and parameters

# Running an example
## Default JSON output
An example for the region of aullene in Southern France is provided. The example contains 3 files
- fuels.ff
- landscape.nc
- aullene.ff

Run the example with

```
cd firefront/examples/aullene/

../../bin/forefire -i aullene.ff
```
The `-i` flag is used to include the ForeFire file, here aullene.ff

The simulation result will be outputed in JSON format.

## GeoJSON output

For data visualization or processing, GeoJSON may be preferred.
To do that, edit aullene.ff and replace dumpMode=json to dumpMode=geojson. Run the simulation. The simulation output will be in a JSON file with GeoJSON structure, with local projection.

Finally, the `ff2geojson.py` script can be used to convert the output file (passed as an argument) to a standard GeoJSON (with EPSG 4326):
```
cd firefront
python py3_tools/forefirepy/ff2geojson.py examples/aullene/1-2009-07-24T15-01-00Z.json
```