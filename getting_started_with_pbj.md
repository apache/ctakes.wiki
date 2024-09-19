-recc python virtual env (venv)

-install artemis

-create a broker 

# Artemis Instructions For making a Broker:
-First download ActiveMQ Artemis here: https://activemq.apache.org/components/artemis/download/<br/>
-Naviagate to the downloaded apache-artemis folder in your command line<br/>
-from there cd into bin, then while in bin, type "./artemis create mybroker" for MAC or for windows "artemis create mybroker"<br/>
-This will prompt a Username and Password which can be anything you want<br/>
-It will also prompt something called `--allow-anonymous`, Press `Y` <br/>
-From here you can now cd into mybroker/bin<br/>
-Once you are in bin again you can run "./artemis run" for MAC or "artemis run" for windows to start the broker<br/>
-Here are more directions if you need more help or clarification<br/>
-https://activemq.apache.org/components/artemis/documentation/1.0.0/running-server.html<br/>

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

