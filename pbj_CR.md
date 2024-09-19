# PbjReceiver

**Populates JCas based upon XMI content read from an Artemis Queue.**

| Parameter name | Parameter description                                 | Example Values    | Default            | Mandatory |
|----------------|-------------------------------------------------------|-------------------|--------------------|-----------|
| ReceiverName   | Your Artemis Username.                                | Joe               | guest              | false     |
| ReceiverPass   | Your Artemis Password.                                | abc123            | guest              | false     |
| ReceiveHost    | The Artemis Host to receive information.              | localhost         | localhost          | false     |
| ReceivePort    | The Artemis Port to receive information.              | 61616             | 61616              | false     |
| ReceiveQueue   | The Artemis Queue to receive information.             | directory/path/   | N/A                |           |
| AcceptStop     | Yes to shut down when the sender sends a stop signal. | yes               | yes                | false     |
