# Prerequisites:

- Have latest cTAKES program installed 
- you need python installed on your computer
- compile 

# Artemis Instructions For making a Broker:
1. Download ActiveMQ Artemis here: https://activemq.apache.org/components/artemis/download/<br/>
2. Navigate to the downloaded apache-artemis-version folder in your command line<br/>
3. Navigate into bin, then use these commands `./artemis create [name of your broker]` for MAC or `artemis create [name of your broker]` for Windows (These commands will create brokers that are needed to run PBJ) <br/>
4. You will be prompted to create a username and password, as well as `--allow-anonymous`, Press `Y` for this option <br/>
5. Now navigate into your brokers' bin folder <br/>
Optional: cTakes should run your broker for you but if it does not work, run the command `./artemis run` for MAC or `artemis run` for Windows to start the broker <br/>

In case you have any more questions follow this [link](https://activemq.apache.org/components/artemis/documentation/1.0.0/running-server.html) for further documentation. <br/>

We want java 17

# Run Your First Example 
1. Start by creating an application configuration in your IDE (I will be using Intellij for this example) <br/>
2. Create a name for it and copy down the information you see in the picture below <br/>

![step3](https://user-images.githubusercontent.com/34665038/181270724-c1dbc854-397a-4b1f-b5db-e194adf074d5.png)<br/>

3. In this next step you will need to have made an artimis broker as well as have python installed, we also recommend creating a venv for this project which you can do by following this [guide](https://docs.python.org/3/library/venv.html) 
4. In the program arguments section include these parameters <br/>
`-p "org/apache/ctakes/pbj/pipeline/StartAllExample"` (path to program you would like to run) <br/>
`-i "org/apache/ctakes/examples/notes/annotated"` (path to input folder) <br/>
`-a "[Destination of your Artemis Broker]"` <br/>
`-v "[Destinaiton of your virtual env]"` <br/>
`-o "output folder" ` <br/>
![step1](https://user-images.githubusercontent.com/34665038/181271047-cf112a93-0d8c-4734-aa21-1281377e6762.png)<br/>


