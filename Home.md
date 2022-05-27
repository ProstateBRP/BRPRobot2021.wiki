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

Software | Category | Version to use | Need building | Dependecies | Tested work under | Links
-- | -- | -- | -- | -- | -- | --
OS | Other SW
Prostate BRP Interface | Slicer Scripted Module | Latest | No | Slicer (binary/built from source) | Ubuntu 20.04 LTS | Slicer 4.11 binary | https://github.com/ProstateBRP/BRPRobot2021/tree/main/SNR/SlicerExtension
  |   |   |  
  |   |   |  
SlicerZFrameRegistration | Slicer Loadable Module | Use the latest commit and replaced a folder with Rebecca's code. | Yes | Slicer (built from source) | Ubuntu 20.04 LTS |   | https://github.com/SlicerProstate/SlicerZFrameRegistrationhttps://github.com/ProstateBRP/BRPRobot2021/tree/main/ZFrameRegistration
SlicerDevelopmentToolbox | Slicer Scripted Modules | https://github.com/QIICR/SlicerDevelopmentToolbox | Yes | Slicer (binary/built from source) | Ubuntu 20.04 LTS |   | https://github.com/QIICR/SlicerDevelopmentToolbox
SlicerOpenIGTLink | Slicer Loadable Modules | Latest | No (Can be installed from extension manager) | Slicer (built from source) | Ubuntu 20.04 LTS |   | https://github.com/openigtlink/SlicerOpenIGTLink
SlicerIGT | Slicer Scripted Modules and Loadable Modules | Latest | No | Slicer (built from source)SlicerIGSIO | Ubuntu 20.04 LTS |   | https://github.com/SlicerIGT/SlicerIGT
Slicer | Application | https://github.com/Slicer/Slicer/releases/tag/v4.11.20210226 | Yes | See link. Note Qt version. | Ubuntu 20.04 LTS |   | https://github.com/Slicer/Slicerhttps://slicer.readthedocs.io/en/latest/developer_guide/build_instructions/index.html
WPI Robot Front-end | ReactJS Web App | Latest |   |   | Windows 10 |   | WPI AIM Lab Bitbucket

<!--EndFragment-->
</body>
</html>
