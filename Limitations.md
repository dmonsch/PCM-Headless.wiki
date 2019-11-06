Currently there are some limitations:
* EventSim is not supported **yet**
* Parallel repetitions (not simulations!) are very buggy and seem to interfere with each other (therefore there is a command line option for the REST interface which makes it possible to disable parallel repetitions globally)
* SimuLizar does not support all types of measuring points (this is a limitation of SimuLizar, not of the headless implementation) - for example, one of the unsupported measuring point types is "AssemblyOperationMeasuringPoint".