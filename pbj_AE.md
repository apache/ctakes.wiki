# ArtemisStarter
**Starts an Apache Artemis broker.**

| Parameter name  | Parameter description                           | Example Values                            | Default  | Mandatory |
|-----------------|-------------------------------------------------|-------------------------------------------|----------|-----------|
| ArtemisBroker   | Your Artemis broker's root directory.           | directory/path/                           |          |           |
| LogFile         | File to which cTAKES Log output should be sent. | directory/path/filename.txt , filename.tx | For Sean | false     |
| OutputDirectory | Directory for all output files.                 | directory/path/                           |          |           |
| Pause           | Pause for some seconds.                         | 0, 3, 10                                  | 0        | false     |
| Wait            | Wait for the process to finish.                 | yes , no                                  | no       | false     |

# ArtemisStopper
**Stops an Apache Artemis broker.**

| Parameter name  | Parameter description                           | Example Values                            | Default  | Mandatory |
|-----------------|-------------------------------------------------|-------------------------------------------|----------|-----------|
| ArtemisBroker   | Your Artemis broker's root directory.           | directory/path/                           |          |           |
| LogFile         | File to which cTAKES Log output should be sent. | directory/path/filename.txt , filename.tx | For Sean | false     |
| OutputDirectory | Directory for all output files.                 | directory/path/                           |          |           |
| Pause           | Pause for some seconds.                         | 0, 3, 10                                  | 0        | false     |
| Wait            | Wait for the process to finish.                 | yes , no                                  | no       | false     |

# PbjJmsSender
**Sends jcas to Artemis Queue using Java Messaging Service (JMS)**

| Parameter name | Parameter description                       | Example Values    | Default            | Mandatory |
|----------------|---------------------------------------------|-------------------|--------------------|-----------|
| SenderName     | Your Artemis Username.                      | Joe               | guest              | false     |
| SenderPass     | Your Artemis Password.                      | abc123            | guest              | false     |
| SendHost       | The Artemis Host to send information.       | localhost         | localhost          | false     |
| SendPort       | The Artemis Port to send information.       | 61616             | 61616              | false     |
| SendQueue      | The Artemis Queue to send information.      | directory/path/   | N/A                |           |
| SendStop       | Yes to send a stop signal to Pbj Receivers. | yes               | yes                | false     |


# PbjStompSender
**Sends jcas to Artemis Queue using the Streaming Text Oriented Messaging Protocol (STOMP)**

| Parameter name | Parameter description                       | Example Values    | Default            | Mandatory |
|----------------|---------------------------------------------|-------------------|--------------------|-----------|
| SenderName     | Your Artemis Username.                      | Joe               | guest              | false     |
| SenderPass     | Your Artemis Password.                      | abc123            | guest              | false     |
| SendHost       | The Artemis Host to send information.       | localhost         | localhost          | false     |
| SendPort       | The Artemis Port to send information.       | 61616             | 61616              | false     |
| SendQueue      | The Artemis Queue to send information.      | directory/path/   | N/A                |           |
| SendStop       | Yes to send a stop signal to Pbj Receivers. | yes               | yes                | false     |


# PbjPipper
**Will pip PBJ based upon user request.**

| Parameter name | Parameter description                                   | Example Values    | Default                 | Mandatory |
|----------------|---------------------------------------------------------|-------------------|-------------------------|-----------|
| PipPbj         | pip or do not pip PBJ.                                  |  yes , no         | yes                     | false     |
| VirtualEnv     | Path to Python virtual environment.                     |  directory/path/  | python dir in $PATH     | false     |
| WorkingDir     | The Working Directory directory.                        | directory/path/   |                         | false     |
| Log            | A name for the streaming logger.                        | MyPipLog          | pip                     | false     |
| LogFile        | File to which cTAKES Log output should be sent.         | directory/path/filename.txt |               | false     |
| OutputDirectory| Directory for all output files.                         |  directory/path/  |                         |           |           
| Pause          | Pause for some seconds.                                 | 0 , 3, 10         |             0           | false     |


