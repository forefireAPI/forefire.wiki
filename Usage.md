ForeFire takes 3 input files to run:
1. **fuels**
   * defines classes of fuels and their parameters
2. **landscape (NetCDF)**
   * data on elevation, wind and fuel in the region of interest
3. **ForeFire file**
   * simulation commands and parameters

# Running an example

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
