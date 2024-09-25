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

For this example we will use the [Piper File Submitter](Piper-File-Submitter).  You can also run the example using a [shell script](Shell+Scripts#runpiperfilesh) if you prefer.

1. Start the Piper File Submitter.  
  - You should see a GUI.  
![](images/PiperSubmitter1.png)
2. Load the piper file in the [ctakes-examples](ctakes-examples) module called [PbjSentencePrinter](ctakes-examples#pbj-sentence-printer).  
  - The GUI should have loaded the piper file and appear as below.  
- In the program arguments section include these parameters <br/>
`-p "[Location of piper file]"`<br/>
`-i "[Location for input]"`<br/>
`-a "[Location of your Artemis Broker]"` <br/>
`-v "[Location of your Python virtual environment]"` <br/>
`-o "[Location for output]" ` <br/>

**IMAGE**

