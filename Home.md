Project Week Oct 15 - Oct 22.

The goal of the project week is to implement the Open IGT Protocol clients/servers using CMake.
We will use the latest OpenIGTLink (compiled elsewhere) to be linked to both WPI and BWH software.

It is expected, but not necessary, that each party will develop an independent bridging software that communicates with their proprietary software via shared memory, peer-to-peer socket communication etc. when a party compiles the other party's software in a simulation mode, this communication with the proprietary software is cut.

[Real mode]
WPI control software ---- WPI bridging software <----[this project] ----> BWH bridging software ---- Slicer

[Simulation mode]
(looping with different responses from simulation patterns) WPI bridging software <----[this project] ----> BWH bridging software (looping with simulated behavioral responses from Slicer)

The goal of the hackason week is to etablish [simulation mode] using https://www.na-mic.org/wiki/ProstateBRP_OpenIGTLink_Communication_June_2013.

Step 1: Create a CMake environment to compile an example code from TrackerClient in and TrackerServer in BWH. Create CMake in the BRPRobot2001 that compiles CMake's in WPI and BWH directory.

(Rebecca: Added String Example CMakeFiles and .cxx files to BRPRobot-bridge-Slicer. Allows us to pull from the GitHub and compile example clients/servers on our individual desktops.)

Hint 
https://github.com/ProstateBRP/CommunicationTest/blob/master/CMakeLists.txt


Step 2: Add WPI_SIMULATION ON/OFF and BWH_SIMULATION ON/OFF in the parent Cmake, pass it to individual CMakes in BWH and WPI directory, and compile different in ON mode and OFF mode.


Step 3: modify TrackerClient in WPI, and TrackerServer in BWH, and changes phases. Specificaly implement the following in BWH, and WPI should respond according to the protocol. Use if(simulation) wisely. Define global variable to store phases.

Hint -- https://github.com/ProstateBRP/CommunicationTest/blob/master/RobotSimulatorTargetingPhase.cxx

>> STRING(CMD_XXXX, START_UP) >>
>> STRING(CMD_XXXX, PLANNING) >>	
>> STRING(CMD_XXXX, CALIBRATION) >>	
>> STRING(CMD_XXXX, TARGETING) >>	
>> STRING (CMD_XXXX, MANUAL) >>	
>> STRING(CMD_XXXX, STOP) >>	
>> STRING(CMD_XXXX, EMERGENCY) >>	
>> GET_TRANSFORM(CURRENT_POSITION) >>	
>> GET_STATUS(CURRENT_STATUS) >> ?? CONFIRM COMMAND STRUCTURE FOR STATUS REQUEST	

Step 4: 




<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}--></style>

|Software | Version | Dependencies |
| -- | -- | --- |
Ubuntu | 20.04 | |
Prostate BRP Interface | https://github.com/ProstateBRP/BRPRobot2021/commit/1bbee4f51913bb2463dd64d028c0770b6ef926dc|SlicerZFrameRegistration, SlicerOpenIGTLink|
SlicerZFrameRegistration | https://github.com/SlicerProstate/SlicerZFrameRegistration/commit/28d43dd19c5052dbcc51ff79a108f91f32e5ea16 replaced a folder with Rebecca's code. | SlicerDevelopmentToolbox |
SlicerDevelopmentToolbox | TBD https://github.com/QIICR/SlicerDevelopmentToolbox | ? |
SlicerOpenIGTLink | TBD https://github.com/openigtlink/SlicerOpenIGTLink | ? |
SlicerIGT | TBD https://github.com/SlicerIGT/SlicerIGT | ? |
Slicer | https://github.com/Slicer/Slicer/releases/tag/v4.11.20210226 | Qt, etc. |

<!--EndFragment-->
</body>
</html>
