This relates to the **[Built Environment](https://github.com/cobleg/ElectricityGridDemandSimulationModel/wiki/Basic-architecture)** module.

The **[Built Environment](https://github.com/cobleg/ElectricityGridDemandSimulationModel/wiki/Basic-architecture)** requires an explicit spatial dimension. This consists of a grid of squares with the vertical lines in the grid representing longitude and the horizontal lines representing latitude. The vertices of each grid square are located using latitude and longitude coordinates. The reference information is stored in a table consisting of the following:
- Columns (fields): Grid Number; Latitude; Longitude.
- Rows: in each row, the value in the corresponding columns. 

With the grid defined, it is necessary to define the size of each grid square. They are identical in size and can be considered to be an absolute unit size of 1. However, a scale can be applied to convert this into a real coordinate set. The scale parameter should correspond to a recognised spatial coordinate system.

All electricity grid connections must be contained within the grid squares. The number of connection points contained within a grid square can vary across the grid. In addition, the spacing between the **[Grid Connection Point](https://github.com/cobleg/ElectricityGridDemandSimulationModel/wiki/Grid-Connection-Point)** s can be variable.

The resulting latitude and longitude of each **[Grid Connection Point](https://github.com/cobleg/ElectricityGridDemandSimulationModel/wiki/Grid-Connection-Point)** is derived from the defined grid square vertices.

Definition: A **[Grid Connection Point](https://github.com/cobleg/ElectricityGridDemandSimulationModel/wiki/Grid-Connection-Point)** represents the spatial point where the electricity grid is connected to a specific **[Fixed Point Connection](https://github.com/cobleg/ElectricityGridDemandSimulationModel/wiki/Grid-Connection-Point)**. 