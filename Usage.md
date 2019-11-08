## Using the provided API for Java
The use of the offered API implementation is straightforward and prevents potential pitfalls. For example, it provides methods to prepare the PCM models for the simulation (building of the transitive closure and conversion of absolute paths to relative ones). Otherwise these tasks have to be performed manually, or you have to make sure in advance that the models are also valid on a different system. To be able to use the API for Java, you simply have to integrate the JAR (which is provided under [Releases](https://github.com/dmonsch/PCM-Headless/releases)) into your application. Be sure to choose the correct version for your use case (_"\*-with-dependencies.jar" if you do not have any PCM related library included in your application, "\*-slim.jar" if your application already consists of the PCM libraries_).

### Structure for using the API
**Step 1 - Create the client**
```java
PCMHeadlessClient client = new PCMHeadlessClient("http://127.0.0.1:8080/");
```
**Step 2 - Check if the backend is reachable**
```java
if (client.isReachable(3000)) {
    ...
}
```
_3000 sets a timeout of 3 seconds in this case_<br><br>
**Step 3 - Prepare the models**
```java
File allocationFile = new File("*.allocation");
File monitorRepositoryFile = new File("*.monitorrepository");
File repositoryFile = new File("*.repository");
File resourceEnvironmentFile = new File("*.resourceenvironment");
File systemFile = new File("*.system");
File usageFile = new File("*.usagemodel");
```
**Step 4 - Prepare the simulation & set the models**
```java
SimulationClient sim = client.prepareSimulation();
sim.setAllocation(allocationFile);
sim.setRepository(repositoryFile);
sim.setSystem(systemFile);
sim.setUsageModel(usageFile);
sim.setResourceEnvironment(resourceEnvironmentFile);
sim.setMonitorRepository(monitorRepositoryFile);
```
**Step 5 - Set the configuration for the simulation**
```java
sim.setSimulationConfig(HeadlessSimulationConfig.builder().type(ESimulationType.SIMULIZAR)
    .repetitions(10).experimentName("Simulation Name").build());
```
**Step 6 - Create the transitive closure and push the data to the backend**
```java
sim.createTransitiveClosure(); // resolves all models that are referenced
sim.sync(); // with this call all parts needed for the simulation are transferred to the backend
```
**Step 7 - Execute the simulation and use the results**
```java
sim.executeSimulation(res -> {
    // do something with the results
});
```

### Usage of the MonitorRepositoryBuilderUtil
This class is often pretty helpful and allows you to quickly create a monitor repository.
```java
MonitorRepositoryBuilderUtil monitorBuilder = new MonitorRepositoryBuilderUtil(repository, system, usage);
monitorBuilder.monitorExternalCalls().monitorUsageScenarios();
monitorBuilder.saveToFile(monitorRepositoryFile, new File("*"));
```

### Example 1 - CoCoME
```java
PCMHeadlessClient client = new PCMHeadlessClient("http://127.0.0.1:8080/");
if (client.isReachable(3000)) {
	System.out.println("Backend erreichbar.");

	File allocationFile = new File("examples/cocome/cocome.allocation");
	File monitorRepositoryFile = new File("examples/cocome/cocome_gen.monitorrepository");
	File repositoryFile = new File("examples/cocome/cocome.repository");
	File resourceEnvironmentFile = new File("examples/cocome/cocome.resourceenvironment");
	File systemFile = new File("examples/cocome/cocome.system");
	File usageFile = new File("examples/cocome/cocome.usagemodel");

	MonitorRepositoryBuilderUtil monitorBuilder = new MonitorRepositoryBuilderUtil(repositoryFile, systemFile,
			usageFile);
	monitorBuilder.monitorExternalCalls().monitorUsageScenarios();
	monitorBuilder.saveToFile(monitorRepositoryFile, new File("examples/cocome/cocome_gen.measuringpoint"));

	SimulationClient sim = client.prepareSimulation();
	sim.setAllocation(allocationFile);
	sim.setRepository(repositoryFile);
	sim.setSystem(systemFile);
	sim.setUsageModel(usageFile);
	sim.setResourceEnvironment(resourceEnvironmentFile);
	sim.setMonitorRepository(monitorRepositoryFile);

	sim.setSimulationConfig(HeadlessSimulationConfig.builder().type(ESimulationType.SIMULIZAR).repetitions(10)
			.experimentName("CoCoME Simulation").build());

	sim.createTransitiveClosure();
	sim.sync();

	long simStart = System.currentTimeMillis();
	boolean success = sim.executeSimulation(res -> {
		System.out.println(res.getValues().size());
		System.out.println("Simulation needed " + (System.currentTimeMillis() - simStart) + "ms");
	});
}
```
### Example 2 - TeaStore
```java
PCMHeadlessClient client = new PCMHeadlessClient("http://127.0.0.1:8080/");
if (client.isReachable(3000)) {
	System.out.println("Backend erreichbar.");

	File allocationFile = new File("examples/teastore/teastore.allocation");
	File repositoryFile = new File("examples/teastore/teastore.repository");
	File monitorRepositoryFile = new File("examples/teastore/teastore.monitorrepository");
	File resourceEnvironmentFile = new File("examples/teastore/teastore.resourceenvironment");
	File systemFile = new File("examples/teastore/teastore.system");
	File usageFile = new File("examples/teastore/teastore.usagemodel");

	SimulationClient sim = client.prepareSimulation();
	sim.setAllocation(allocationFile);
	sim.setRepository(repositoryFile);
	sim.setSystem(systemFile);
	sim.setUsageModel(usageFile);
	sim.setResourceEnvironment(resourceEnvironmentFile);
	sim.setMonitorRepository(monitorRepositoryFile);

	sim.setSimulationConfig(HeadlessSimulationConfig.builder().type(ESimulationType.SIMUCOM)
			.experimentName("TeaStore Simulation").maximumMeasurementCount(50000)
			.simulationTime(500000).repetitions(10).build());

	sim.createTransitiveClosure();
	sim.sync();

	long simStart = System.currentTimeMillis();
	boolean success = sim.executeSimulation(res -> {
		System.out.println(res.getValues().size());
		System.out.println("Simulation needed " + (System.currentTimeMillis() - simStart) + "ms");
	});
}
```

## Using the REST interface directly
TODO