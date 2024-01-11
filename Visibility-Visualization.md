CASA is designing a new visibility visualization application. 

## Development Plan and MileStones 
* [Initial Prototype](link to milestone) : May 2024
* [Alpha Release](link to milestone) : ....


## Design
Functional layers : Front-end GUI and Back-end non-interactive application. 

### Back-end
* Data I/O : Read visibilities with appropriate HTC infrastructure. API is Python + parallelization as needed. (e.g. xradio)
* Data transforms and reductions : Convert the raw visibilities into averaged or other derived quantities to be rendered on a display or saved to disk. API is Python calls with parallelization as needed (e.g. astro-viper + graph-viper)

### Front end for rendering and interaction
This package (casagui) implements the front-end GUI, and provides multiple options for how to construct an application where one can view plot results and interact with data selection, plot selection/setup options and flagging options. 

* Design and Usage documentation may be found HERE

