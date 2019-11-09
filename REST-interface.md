## Global Endpoints
* [Heartbeat](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/ping.md): `GET /rest/ping`
* [Get State](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/getstate.md): `GET /rest/state`
* [Clear Simulation Data](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/clear.md): `GET /rest/clear`
* [Prepare Simulation](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/prepare.md): `GET /rest/prepare`

## Simulation specific endpoints
In the following {id} stands for the ID of the prepared simulation. This ID is obtained by calling the end point for "Prepare Simulation". 
***
* [Get State](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/state.md): `GET /rest/{id}/state`
* [Clear Simulation Data](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/clear.md): `GET /rest/{id}/clear`
* [Get Simulation Results](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/results.md): `GET /rest/{id}/results`
* [Start Simulation](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/start.md): `GET /rest/{id}/start`<br>
***

* [Add Model to the Simulation](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/set_type.md): `POST /rest/{id}/set/{type}`
* [Set Simulation Configuration](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/set_config.md): `POST /rest/{id}/set/config`

## Common Request Order
1. [Heartbeat](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/ping.md)
2. [Prepare Simulation](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/prepare.md)
3. [Add Model to the Simulation](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/set_type.md)
4. [Set Simulation Configuration](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/set_config.md)
5. [Start Simulation](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/start.md)
6. [Get State](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/state.md) (until Simulation is marked as "finished")
7. [Get Simulation Results](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/results.md)