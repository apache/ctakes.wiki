# Prerequisites:

- Apache cTAKES 
- Python virtual environment
- Apache Artemis broker 

# Instructions For making an Artemis Broker:
1. Download Apache ActiveMQ Artemis here: https://activemq.apache.org/components/artemis/download/<br/>
2. In a terminal, navigate to the apache-artemis folder<br/>
3. Navigate into bin, then use these commands `./bin/artemis create [name of your broker]` for Mac and Linux or `bin\artemis create [name of your broker]` for Windows 
 - You will be prompted to create a username and password, as well as `--allow-anonymous`, Press `Y` for this option 

You should now have an Artemis broker and can now run PBJ

For more information see [apache-artemis documentation](https://activemq.apache.org/components/artemis/documentation/1.0.0/running-server.html). <br/>

# Run Your First Example

