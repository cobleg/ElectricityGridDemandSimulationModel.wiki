Each **[Grid Connection Point](https://github.com/cobleg/ElectricityGridDemandSimulationModel/wiki/Grid-Connection-Point)** defined by the [Built Environment](https://github.com/cobleg/ElectricityGridDemandSimulationModel/wiki/Basic-architecture) has a derived demand for electrical power. The level of demand is defined by a production function such as this:

<img src="https://render.githubusercontent.com/render/math?math=Q=AK^\alpha L^\beta E^\gamma M^\delta S^\eta">

Where:
- Q is the quantity of output being produced
- A is a technology component
- K is the productive capital stock employed in the production of Q
- L is the labour hours input to produce Q
- E is the quantity of energy (which could be electrical power) consumed in the production of Q
- M is the quantity of materials consumed in the production of Q
- S is the quantity of services consumed in the production of Q

The parameters <img src="https://render.githubusercontent.com/render/math?math=\alpha, \beta, \gamma, \delta, \eta"> are technical coefficients that scale the quantity relationship of each productive input and the quantity of output

# Defining production in space
Given the defined coordinates inherited from the Built Environment, we can define location ***i*** where the production occurs. We can add this as a subscript to the above production function:

<img src="https://render.githubusercontent.com/render/math?math=Q_i=A_i K_i^\alpha L_i^\beta E_i^\gamma M_i^\delta S_i^\eta">

# Defining production in time
Similarly, we can define a time subscript ***t*** for when the production occurs:
<img src="https://render.githubusercontent.com/render/math?math=Q_{it}=A_{it} K_{it}^\alpha L_{it}^\beta E_{it}^\gamma M_{it}^\delta S_{it}^\eta">

# More information
There is way more to say about production functions, but it has all been said before. Here are a few references for those seeking further information:
[Production function, from Wikipedia, the free encyclopedia](https://en.wikipedia.org/wiki/Production_function)