# CCAT

Soar agents that fly a simulated aircraft in [X-Plane](https://www.x-plane.com/), connected through NASA's [XPlaneConnect](https://github.com/nasa/XPlaneConnect). The project is a Maven build (`XPlaneSoarConnector`) that mixes Java and Kotlin and runs the agents on [JSoar](https://github.com/soartech/jsoar).

## What is in it

- `agents/`: the X-Plane agents. `CopilotTakeoffAgent` runs a Soar copilot through takeoff, `AutoTakeoff` is an automated takeoff, and `InteractiveAgent` takes commands from the user.
- `xplane/`: the connector and the user interface, including waypoint control and sensor displays.
- `util/VotingLogic`: checks GPS, IMU and LIDAR position readings against each other, using altitude based horizontal thresholds taken from the [AHMIIAS](https://github.com/loonwerks/AHMIIAS) AADL sensor library.
- `main/StartAgents`: finds every agent class on the classpath and starts those that run on startup.
- `main/SendEngineFailure`: injects an engine failure for testing.
- `externals/`: the XPlaneConnect, JSoar and FreeTTS jars the project uses.

## Requirements

- Java 8 or later and Maven
- X-Plane with the XPlaneConnect plugin installed

## Build and run

```sh
mvn compile
```

Start X-Plane, then run `main.StartAgents`.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
