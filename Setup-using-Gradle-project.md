The following steps are required to set up the project using Gradle:
1. Clone or download the repository. `git clone https://github.com/dmonsch/PCM-Headless/`.
2. Import the Gradle projects in your IDE or execute the Gradle tasks from the command line. We used Java 12 to build the project, but it should also work fine with all versions >8.
3. Build all projects using the Gradle tasks `clear build jar`.
4. If you want to use the REST interface, additionally execute the Gradle task `bootJar`
5. Please make sure that you always supply the Java agent at startup, otherwise errors will occur during runtime.<br>`java -javaagent:[...]/git/org.pcm.headless.agent/build/libs/agent.jar -jar [...]/git/org.pcm.headless.rest/build/libs/PCM-Headless-REST-{version}.jar`