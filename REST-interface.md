## Global Endpoints
* [Heartbeat](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/ping.md): `GET /rest/ping`
* [Get State](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/getstate.md): `GET /rest/state`
* [Clear Simulation Data](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/clear.md): `GET /rest/clear`
* [Prepare Simulation](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/prepare.md): `GET /rest/prepare`

## Simulation specific endpoints
In the following {id} stands for the ID of the prepared simulation. This ID is obtained by calling the end point for "Prepare Simulation". 

* [Get State](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/state.md): `GET /rest/{id}/state`
* [Clear Simulation Data](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/clear.md): `GET /rest/{id}/clear`
* [Get Simulation Results](https://github.com/dmonsch/PCM-Headless/blob/master/documentation/spec/results.md): `GET /rest/{id}/results`

## Common Request Order