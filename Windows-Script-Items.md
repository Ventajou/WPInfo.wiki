## Overview
WPInfo supports running scripts written in any language that the WScript.exe interpreter can handle correctly. There are, however, some caveats to running scripts.

* The script will be run as the same user account that runs WPInfo. There's no support for privilege elevation, running as a different user etc.
* The ONLY output that will be displayed is that written with WScript.Echo (and its equivalents in other scripting tongues). WPInfo won't display errors or allow any form of input to the script
* The script will be auto-killed once its timeout is reached. You probably don't want to have long-running scripts anyway, as all scripts in your information will be executed sequentially - so if you have 10 scripts each taking 5 seconds, it will take almost a minute for WPInfo to run them, collate the information and update the display.

## Creating a Script
You can get to the Script Editor in multiple ways - either from the Custom Data menu or by clicking the Windows Script item in the list of Data elements.

[[/images/WSHScriptEditor.png|Windows Script Item Editor]]

Click New to create a new Script, and define the script details. You'll set four pieces of information:
* Script ID - this is for you to identify the query later
* Script Path - this is the path to your Windows Script file (including the extension). If you specify a fully qualified path, that path should be available wherever you run WPInfo. If you set a relative path (like "Scripts\Custom1.VBS") the path should be relative to the "current directory" - also known as the "Directory to Start In" in a scheduled task or shortcut
* Parameters for the script.

[[/images/WSHScriptEditor-New+Edit.png|Windows Script Item Editor - New or Edit Item]]

If your script is valid, the information will be retrieved and displayed as part of your text information. If the time for your script exceeds its timeout period it will almost certainly be killed mid-operation; in which case you will not see any of its output. Make sure the timeout is long enough for your script!