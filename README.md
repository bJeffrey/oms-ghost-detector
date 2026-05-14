# About

The primary objective of the Ghost Detector Hackathon application is to enable users to jump into OMS/UCI concepts and better understand the normalized behavior of capabilities. The application connects to an ASB and displays participants who publish messages on a hackathon webpage. The webpage is an interactive hackathon progress monitor where participants can view prompts and test their own Ghost Detector services. 

**Training Video:** [GhostDetector Installation Video.mp4](./GhostDetector%20Installation%20Video.mp4)

> [!NOTE]
> **Network Access:** While the application hosts a webserver at `localhost:8080` by default, it can be configured to bind to a specific IP address to make it accessible over a network. See the Configuration section below.

```mermaid
graph TB

    classDef invisible height:0,width:120,stroke-width:0

    subgraph GhostDetector[Ghost Detector Monitor Service]
        GUI["Hackathon Frontend"] <-->
        MonitorService["Hackathon Backend /<br/> Solution Validation"] <-->
        JavaCAL[Java CAL]
    end

    subgraph Browser[" "]
        browser["Internet Browser <br/> &lt;hackathon.com:8080&gt;"]
        class browser invisible
    end

    subgraph ServiceA[Ghost Detector Service B]
        Solutions1[Hackathon Solution] <-->
        JavaCAL2[Java CAL]
    end
    subgraph ServiceB[Ghost Detector Service A]
        Solutions2[Hackathon Solution] <-->
        C++CAL[C++ CAL]
    end

    subgraph ActiveMQ[" "]
        activeMQ["ActiveMQ Server"]
        class activeMQ invisible
    end

    %% Connections
    GUI <-- HTTP --> Browser
    JavaCAL <-- XML --> ActiveMQ
    ActiveMQ <-- XML ---> C++CAL
    ActiveMQ <-- XML ---> JavaCAL2
```
<br/>

# Requirements

> [!WARNING]
> **Version Constraints:** We cannot guarantee compatibility with Java versions other than Java 8. Additionally, if you are building from source, Maven versions 4.0.0+ are incompatible with Java 8. Please use Maven 3.8.8 or lower.

| Requirement | Details |
|---|---|
| **Operating System** | Linux or Windows |
| **Message Broker** | ActiveMQ Server version 5.8.0 or newer |
| **Runtime** | Java 8 (JRE or JDK) with `JAVA_HOME` set as an OS environment variable |
| **Build Tool** | Maven 3.8.8 (Required only if building from source). Configured to pull from local-repo. |

# Docker

## Build Docker Container & Run

This builds and starts the container plus starts the ASB:
```sh
docker compose up --build
```

## Only Run Container

This just runs the container and ASB (if already built):
```sh
docker compose up
```

# Compiling Ghost Detector Hackathon Application

Execute from the project root directory:

```bash
mvn clean package
```

# Executing Ghost Detector Hackathon Application

**Executing Binary:** (Execute from the `/target` directory after compiling):

* **Linux:** `./RunGhostDetector.sh`
* **Windows:** `RunGhostDetector.bat`

**From source:** (Execute from the project root directory):

* `mvn spring-boot:run`

# Configuring Webserver and ASB Addresses

### Webserver Binding (Binary)
By default, the application binds to `localhost:8080`. To change this, edit the appropriate run script or execute the compiled `.jar` directly to pass the desired IP address and port as command line arguments:

* `-Dserver.address=XXX.XXX.XXX.XXX`
* `-Dserver.port=XXXX`

*(Note: The `RunGhostDetector.bat` script does not automatically pass trailing arguments to Java. You must edit the `java -jar...` line inside the script to include these flags).*

### Webserver Binding (Maven)
Edit the `application.properties` file directly:

* `server.address=XXX.XXX.XXX.XXX`

### ActiveMQ (ASB) Address
By default, the application expects the ActiveMQ Message Broker to be running locally. If your ActiveMQ server is hosted on a different machine, you must edit the `<URL>` tag within the **`CALConfig.xml`** file (located in `/target` after building):

```xml
<!-- Inside CALConfig.xml -->
<Connections>
  <Connection>
    <Name>default</Name>
    <Type>uci.types.MessageType</Type>
    <URL>failover://tcp://XXX.XXX.XXX.XXX:61616</URL>
  </Connection>
</Connections>
```

<a id="configuring-maven"></a>

# Configuring Maven

To use Maven in an offline/airgapped environment, you must configure your Maven settings to use the included `local-repo` folder as its source for dependencies. By default, Maven will use the settings file defined in the `~/.m2` folder (`settings.xml`). You will either need to update the settings in this location or supply an alternate settings file with each `mvn` command using the CLI option (e.g. `-s /path/to/custom/settings.xml`).

### Specific settings of interest:

* `<localRepository>/path/to/ghost-detector/local-repo</localRepository>`
* `<offline>true</offline>`

### Minimal example of a viable `settings.xml` file:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">
    <localRepository>/path/to/ghost-detector/local-repo</localRepository>
    <interactiveMode/>
    <offline>true</offline>
    <pluginGroups/>
</settings>
```

# Distributing Ghost Detector Hackathon Application

Compress the following four files found in `/target` after compiling:

* `CALConfig.xml`
* `RunGhostDetector.sh`
* `RunGhostDetector.bat`
* `spring-boot-ghost-detector-<version>.jar`

