Shell Scripts included in the bin/ directory of a cTAKES installation.  
These scripts can only be run in a cTAKES installation.  
They cannot be used within a source code project.


### deprecated-ant.bat
<details>
<summary>Windows shell script </summary>

``` bat

@REM
@REM

@rem simple script to run ant
@setlocal
@call %~dp0deprecated-setenv.bat
java -cp %ANT_CP% org.apache.tools.ant.Main %1 %2 %3 %4 %5 %6 %7 %8 %9
@endlocal
```
</details>


### deprecated-setenv.bat
<details>
<summary>Windows shell script </summary>

``` bat

@REM
@REM


@rem determine CTAKES_HOME - set it to the parent of the directory in which this file is located
@set CURDIR=%cd%
@set BINDIR=%~dp0
@rem change to CTAKES_HOME dir and save the directory
@cd %BINDIR%..
@set CTAKES_HOME=%cd%
@rem change back to the original directory
@cd %CURDIR%

@rem -------------------------------------------
@rem customize these variables to match your environment
@rem -------------------------------------------

@rem add 64-bit MS SQL Server authentication library to path
@rem modify this accordingly if you are using the 32-bit jdk
@set PATH=%PATH%;%CTAKES_HOME%\lib\auth\x64

@rem -------------------------------------------
@rem end customizations.  The following is environment-independent
@rem -------------------------------------------

@set ANT_CP=%CTAKES_HOME%\lib\ant-1.9.2.jar;%CTAKES_HOME%\lib\ant-launcher-1.9.2.jar;%CTAKES_HOME%\lib\ant-contrib-1.0b3.jar
@set CLASSPATH="%CTAKES_HOME%\desc\;%CTAKES_HOME%\resources\;%CTAKES_HOME%\config\;%CTAKES_HOME%\lib\*"
```
</details>


### getUmlsDictionary.bat
<details>
<summary>Windows shell script </summary>

``` bat

@ECHO OFF
::
::
::
::   Starts a simple gui to fetch the cTAKES umls (snomed, rxnorm) dictionary.
::::
:: Requires JAVA JDK 17
::

@REM The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" %LOG4J_PARM% -Xms512M -Xmx3g %DICT_DOWNLOADER% %*

cd %CURRENT_DIR%

:end
```
</details>


### getUmlsDictionary.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

#!/bin/sh
#
#
#
#   Starts a simple gui to fetch the cTAKES umls (snomed, rxnorm) dictionary.
#
# Requires JAVA JDK 17
#

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $DICT_DOWNLOADER "$@"
```
</details>


### runClinicalPipeline.bat
<details>
<summary>Windows shell script </summary>

``` bat

@ECHO OFF
::
::
::
::   Runs the default clinical pipeline on files in the input directory specified by -i {directory}
::   Writes .xmi files to the output directory specified by --xmiOut {directory}
::   Uses UMLS credentials specified by --user {username} --pass {password}
::   Can also use a custom dictionary with -l {dictionaryConfigFile}
::
::
:: Requires JAVA JDK 1.8+
::

@REM The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" -Xms512M -Xmx3g %PIPE_RUNNER% -p %FAST_PIPER% %*

cd %CURRENT_DIR%

:end
```
</details>


### runClinicalPipeline.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

#!/bin/sh
#
#
#
#   Runs the default clinical pipeline on files in the input directory specified by -i {directory}
#   Writes .xmi files to the output directory specified by --xmiOut {directory}
#   Uses UMLS credentials specified by --key {umlsKey}
#   Can also use a custom dictionary with -l {dictionaryConfigFile}
#
#
# Requires JAVA JDK 17
#

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER -p $FAST_PIPER "$@"
```
</details>


### runDictionaryCreator.bat
<details>
<summary>Windows shell script </summary>

``` bat

@REM
@REM

@REM The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java  -cp "%CLASS_PATH%"  -Xms512M -Xmx3g  org.apache.ctakes.gui.dictionary.DictionaryCreator
  
cd %CURRENT_DIR%
:end
```
</details>


### runDictionaryCreator.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

#
#
# Requires JAVA JDK 17
#

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g org.apache.ctakes.gui.dictionary.DictionaryCreator
```
</details>


### runPiperCreator.bat
<details>
<summary>Windows shell script </summary>

``` bat

@REM
@REM

@REM The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java  -cp "%CLASS_PATH%"  %ALL_IMPL% -Xms512M -Xmx3g  org.apache.ctakes.gui.pipeline.PiperCreator
  
cd %CURRENT_DIR%
:end
```
</details>


### runPiperCreator.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

#
#
# Requires JAVA JDK 17
#

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

ALL_IMPL=""
if [ "$1" = "-a" ]; then
  ALL_IMPL="-Dctakes.gui.all-impls=XX"
elif [ "$1" = "-h" ]; then
  echo "Adding -h will also add unofficial components"
  exit
fi


cd $CTAKES_HOME

java -cp "$CLASS_PATH" $ALL_IMPL -Xms512M -Xmx3g org.apache.ctakes.gui.pipeline.PiperCreator
```
</details>


### runPiperFile.bat
<details>
<summary>Windows shell script </summary>

``` bat

@ECHO OFF
::
::
::
::   Runs the pipeline in the piper file specified by -p {piperfile}
::   with any other provided parameters.  Standard parameters are:
::   -i , --inputDir {inputDirectory}
::   -o , --outputDir {outputDirectory}
::   -s , --subDir {subDirectory}  (for i/o)
::   --xmiOut {xmiOutputDirectory} (if different from -o)
::   -l , --lookupXml {dictionaryConfigFile} (fast only)
::   --key {umlsKey}
::   -? , --help
::
::   Other parameters may be declared in the piper file using the cli command:
::     cli {parameterName}={singleCharacter}
::   For instance, for declaration of ParagraphAnnotator path to regex file optional parameter PARAGRAPH_TYPES_PATH,
::   in the custom piper file add the line:
::     cli PARAGRAPH_TYPES_PATH=t
::   and when executing this script use:
::      runPiperFile -p path/to/my/custom.piper -t path/to/my/custom.bsv  ...
::
:: Requires JAVA JDK 17
::

@REM The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" -Xms512M -Xmx3g %PIPE_RUNNER% %*

cd %CURRENT_DIR%

:end
```
</details>


### runPiperFile.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

#!/bin/sh
#
#
#
#   Runs the pipeline in the piper file specified by -p (piperfile)
#   with any other provided parameters.  Standard parameters are:
#     -i , --inputDir {inputDirectory}
#     -o , --outputDir {outputDirectory}
#     -s , --subDir {subDirectory}  (for i/o)
#     --xmiOut {xmiOutputDirectory} (if different from -o)
#     -l , --lookupXml {dictionaryConfigFile} (fast only)
#     --key {umlsKey}
#     -? , --help
#
#   Other parameters may be declared in the piper file using the cli command:
#     cli {parameterName}={singleCharacter}
#   For instance, for declaration of ParagraphAnnotator path to regex file optional parameter PARAGRAPH_TYPES_PATH,
#   in the custom piper file add the line:
#     cli PARAGRAPH_TYPES_PATH=t
#   and when executing this script use:
#      runPiperFile -p path/to/my/custom.piper -t path/to/my/custom.bsv  ...
#
# Requires JAVA JDK 17
#

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER "$@"
```
</details>


### runPiperGUI.bat
<details>
<summary>Windows shell script </summary>

``` bat

@ECHO OFF
::
::
::
::   Runs the pipeline in a piper file using a GUI.
::::
:: Requires JAVA JDK 1.8+
::

@REM The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" -Xms512M -Xmx3g %PIPE_RUNNER_GUI% %*

cd %CURRENT_DIR%

:end
```
</details>


### runPiperGUI.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

#!/bin/sh
#
#
#
#   Runs the pipeline in a piper file using a GUI.
#
# Requires JAVA JDK 17
#

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER_GUI "$@"
```
</details>


### runPiperSubmitter.bat
<details>
<summary>Windows shell script </summary>

``` bat

@ECHO OFF
::
::
::
::   Runs the pipeline in a piper file using a GUI.
::::
:: Requires JAVA JDK 1.8+
::

@REM The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" -Xms512M -Xmx3g %PIPE_RUNNER_GUI% %*

cd %CURRENT_DIR%

:end
```
</details>


### runPiperSubmitter.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

#!/bin/sh
#
#
#
#   Runs the pipeline in a piper file using a GUI.
#
# Requires JAVA JDK 17
#

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g $PIPE_RUNNER_GUI "$@"
```
</details>


### runctakesCPE.bat
<details>
<summary>Windows shell script </summary>

``` bat

@REM
@REM

SETLOCAL

@REM The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

java -cp "%CLASS_PATH%" -Xms512M -Xmx3g org.apache.uima.tools.cpm.CpmFrame

cd %CURRENT_DIR%

:end
ENDLOCAL
```
</details>


### runctakesCPE.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

#
#

# Requires JAVA JDK 17+

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g org.apache.uima.tools.cpm.CpmFrame "$@"
```
</details>


### runctakesCVD.bat
<details>
<summary>Windows shell script </summary>

``` bat

@REM
@REM

@REM If you plan to use the UMLS Resources, set/export env variables
@REM  set ctakes.umlsuser=[username]
@REM  set ctakes.umlspw=[password]
@REM For example:
@REM   set ctakes.umlsuser=myusername
@REM   set ctakes.umlspw=mypassword
@REM or add the properties
@REM   -Dctakes.umlsuser=[username] -Dctakes.umlspw=[password]
@REM for example:  
@REM   -Dctakes.umlsuser=myusername -Dctakes.umlspw="mypassw@rd"

@REM The setenv script sets up the environment needed by cTAKES.
@call %~sdp0\setenv.bat

cd %CTAKES_HOME%

IF "%~1"=="" GOTO NoParam

IF NOT "%~2"=="" GOTO MoreThanOneParam

if exist "%CTAKES_HOME%\%1" (
  echo CVD will load AE "%CTAKES_HOME%\%1"
  java -cp "%CLASS_PATH%" -Xms512M -Xmx3g org.apache.uima.tools.cvd.CVD -desc "%1"
) else (
  echo Unable to find descriptor "%1"
  GOTO NoParam
)
  
GOTO ChangeBack

:NoParam
  echo Use the GUI to select the AE to load
  java -cp "%CLASS_PATH%" -Xms512M -Xmx3g org.apache.uima.tools.cvd.CVD
GOTO ChangeBack


:MoreThanOneParam
  echo You entered more than one parameter. Second parameter is "%2" 

:ChangeBack
cd %CURRENT_DIR%
:end
```
</details>


### runctakesCVD.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

#
#

# Requires JAVA JDK 17

# Sets up environment for cTAKES
. ${HOME}/setenv.sh

cd $CTAKES_HOME

java -cp "$CLASS_PATH" -Xms512M -Xmx3g org.apache.uima.tools.cvd.CVD "$@"
```
</details>


### setenv.bat
<details>
<summary>Windows shell script </summary>

``` bat

@ECHO OFF
::
::
::
::   Runs the default clinical pipeline on files in the input directory specified by -i {directory}
::   Writes .xmi files to the output directory specified by --xmiOut {directory}
::   Uses UMLS credentials specified by --user {username} --pass {password}
::   Can also use a custom dictionary with -l {dictionaryConfigFile}
::
::
:: Requires JAVA JDK 1.8+
::

@REM Guess CTAKES_HOME if not defined
set CURRENT_DIR=%cd%
if not "%CTAKES_HOME%" == "" goto gotHome
set CTAKES_HOME=%CURRENT_DIR%
if exist "%CTAKES_HOME%\bin\runClinicalPipeline.bat" goto okHome
cd ..
set CTAKES_HOME=%cd%

:gotHome
if exist "%CTAKES_HOME%\bin\runClinicalPipeline.bat" goto okHome
echo The CTAKES_HOME environment variable is not defined correctly
echo This environment variable is needed to run this program
goto end

:okHome
@set PATH=%PATH%;%CTAKES_HOME%\lib\auth\x64
@REM use JAVA_HOME if set
if exist "%JAVA_HOME%\bin\java.exe" set PATH=%JAVA_HOME%\bin;%PATH%

set CLASS_PATH=%CTAKES_HOME%\desc\;%CTAKES_HOME%\resources\;%CTAKES_HOME%\config\*;%CTAKES_HOME%\lib\*
REM set LOG4J_PARM=-Dlog4j.configuration="file:\%CTAKES_HOME%\config\log4j.xml"
set PIPE_RUNNER=org.apache.ctakes.core.pipeline.PiperFileRunner
set PIPE_RUNNER_GUI=org.apache.ctakes.gui.pipeline.PiperRunnerGui
set DICT_DOWNLOADER=org.apache.ctakes.gui.dictionary.DictionaryDownloader

set FAST_PIPER=resources\org\apache\ctakes\clinical\pipeline\DefaultFastPipeline.piper
```
</details>


### setenv.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

PRG="$0"
while [ -h "$PRG" ]; do
  ls=`ls -ld "$PRG"`
  link=`expr "$ls" : '.*-> \(.*\)$'`
  if expr "$link" : '/.*' > /dev/null; then
    PRG="$link"
  else
    PRG=`dirname "$PRG"`/"$link"
  fi
done
PRGDIR=`dirname "$PRG"`

# Only set CTAKES_HOME if not already set
[ -z "$CTAKES_HOME" ] && CTAKES_HOME=`cd "$PRGDIR/.." >/dev/null; pwd`

CLASS_PATH=$CTAKES_HOME/desc/:$CTAKES_HOME/resources/:$CTAKES_HOME/config/*:$CTAKES_HOME/lib/*
#LOG4J2_PARM=-Dlog4j.configuration=file:$CTAKES_HOME/config/log4j2.xml
PIPE_RUNNER=org.apache.ctakes.core.pipeline.PiperFileRunner
PIPE_RUNNER_GUI=org.apache.ctakes.gui.pipeline.PiperRunnerGui
DICT_DOWNLOADER=org.apache.ctakes.gui.dictionary.DictionaryDownloader

FAST_PIPER=resources/org/apache/ctakes/clinical/pipeline/DefaultFastPipeline.piper
```
</details>


### ytexweb.bat
<details>
<summary>Windows shell script </summary>

``` bat

@REM
@REM

@rem simple script to start jetty with the desc\ctakes-ytex-web web app
@rem YOU MUST use a java JDK, not JRE.
@rem typical windows Paths include the JRE, not the JDK
@rem do one of the following:
@rem * change java in this script to the full path of java from the JDK
@rem * or modify setenv.bat to put the JDK bin directory at the beginning of the path
@rem * or modify the PATH system environment variable and put the JDK bin directory at the beginning
@setlocal
@call %~dp0setenv.bat
@REM java -cp "%CLASSPATH%" -Dlog4j.configuration="file:\%CTAKES_HOME%\config\log4j.xml" -XX:MaxPermSize=128m -Xmx512m org.eclipse.jetty.runner.Runner "%CTAKES_HOME%\desc\ctakes-ytex-web"
java -cp "%CLASSPATH%" -XX:MaxPermSize=128m -Xmx512m org.eclipse.jetty.runner.Runner "%CTAKES_HOME%\desc\ctakes-ytex-web"
@endlocal
```
</details>


### ytexweb.sh
<details>
<summary>Linux / Mac shell script </summary>

``` sh

#! /bin/sh
#
#

# simple script to start jetty with the desc/ctakes-ytex-web web app
# Requires JAVA JDK 17
#
# Sets up environment for cTAKES
. ${HOME}/setenv.sh

java -cp "${CLASSPATH}" -XX:MaxPermSize=128m -Xmx512m org.eclipse.jetty.runner.Runner ${CTAKES_HOME}/desc/ctakes-ytex-web

```
</details>

