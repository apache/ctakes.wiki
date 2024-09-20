Prerequisites:

Have latest cTAKES program installed 
you need python installed on your computer


-recc python virtual env (venv)

# Artemis Instructions For making a Broker:
1. Download ActiveMQ Artemis here: https://activemq.apache.org/components/artemis/download/<br/>
2. Navigate to the downloaded apache-artemis-version folder in your command line<br/>
3. Navigate into bin, then use these commands `./artemis create [name of your broker]` for MAC or `artemis create [name of your broker]` for Windows (These commands will create brokers that are needed to run PBJ) <br/>
4. You will be prompted to create a username and password, as well as `--allow-anonymous`, Press `Y` for this option <br/>
5. Now navigate into your brokers' bin folder <br/>
6. Run the command `./artemis run` for MAC or `artemis run` for Windows to start the broker <br/>

Incase you have any more questions follow this [link](https://activemq.apache.org/components/artemis/documentation/1.0.0/running-server.html) for further documentation. <br/>


# Running an Example
-You can start running an example by creating an application configuration<br/>
-You can call it whatever you want, we called it "StartAllExample"<br/>
-Copy down the information you see in the picture below <br/>
![step3](https://user-images.githubusercontent.com/34665038/181270724-c1dbc854-397a-4b1f-b5db-e194adf074d5.png)<br/>
-p "org/apache/ctakes/pbj/pipeline/StartAllExample" <br/>
-i "org/apache/ctakes/examples/notes/annotated" <br/>
-a "[Destination of your Artemis Broker]" <br/>
-d "[Destinaiton of your python.exe]" <br/>
![step1](https://user-images.githubusercontent.com/34665038/181271047-cf112a93-0d8c-4734-aa21-1281377e6762.png)<br/>

-location of broker

