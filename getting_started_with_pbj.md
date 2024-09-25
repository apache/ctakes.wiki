# Prerequisites:

- cTAKES 
- Python 
- Artemis 

# Artemis Instructions For making a Broker:
1. Download Apache ActiveMQ Artemis here: https://activemq.apache.org/components/artemis/download/<br/>
2. In a terminal, navigate to the apache-artemis folder<br/>
3. Navigate into bin, then use these commands `./bin/artemis create [name of your broker]` for Mac and Linux or `bin\artemis create [name of your broker]` for Windows 
 - You will be prompted to create a username and password, as well as `--allow-anonymous`, Press `Y` for this option 

You should now have an Artemis broker and can now run the following pbj example below

For more information see [apache-artemis documentation](https://activemq.apache.org/components/artemis/documentation/1.0.0/running-server.html). <br/>

# Run Your First Example 
1. Create a run configuration with the parameters below. <br/>
- Java Version: `Java-17`
- ClassPath: `ctakes-examples`
- Main class: `org.apache.ctakes.core.pipeline.PiperFileRunner`
- In the program arguments section include these parameters <br/>
`-p "PbjSentencePrinter"` (path to program you would like to run) <br/>
`-i "org/apache/ctakes/examples/notes/annotated"` (path to input folder) <br/>
`-a "[Destination of your Artemis Broker]"` <br/>
`-v "[Destinaiton of your virtual env]"` <br/>
`-o "output folder" ` <br/>
2. For this example I will be using Intellij and it should look like the image below <br/>

![step3](images/pbj_example_1.png)<br/>

3. In this next step you will need to have made an artimis broker as well as have python installed, we also recommend creating a venv for this project which you can do by following this [guide](https://docs.python.org/3/library/venv.html) 

![step1](images/pbj_example_2.png)<br/>


