# Summary/Purpose
The DEPS.VerifyEvent reads kafka messages and compares against an expected response 
# Inputs
The inputs to DEPS.VerifyEvent are deviceSerialId (required), eventType (required), and jsonFilename (optional)

**deviceSerialId** is the serial ID of the target device.

**eventType** is the expected event of the message

**jsonFilename** contains the expected message to be verified from Kafka for DEP; the content of the jsonFilename depends on the event type. jsonFilename is an optional parameter.

The possible values of eventType are:

**Informational Device Events**

1)	DeviceConnected
2)	DeviceDisconnected
3)	DeviceConnectionDenied
4)	DeviceConfigurationElementDeploymentState
5)	SoftwareConfigManifestProcessingCompleted

**Alert**

6)	AlertAcknowledged
7)	AlertCleared
8)	AlertTriggered
9)	AlertUnacknowledged

**Device Configuration**

10)	SoftwareConfigElementStateChanged

**Clinical Action**

11)	CareTypeSessionChanged
12)	OperatorSessionChanged
13)	PatientSessionChanged

**Device State**

14)	BatteryStatus
15)	ModuleAttached
16)	ModuleDetached
17)	ModuleDisabled
18)	OperatingModeChanged

**Security**

19)	UserAuthentication

**Maintenance**

20)	MaintenanceDataReceived
21)	DevicePostResultsDataReceived
22)	LvpPostResultsDataReceived

**UserInteraction**

23)	ModuleDoorOperated
24)	ModuleKeyPressed
25)	DeviceKeyPressed

**Unhandled**

26)	UnhandledDeviceEvent
# Outputs
DEPS.VerifyEvent provides a Boolean that indicates whether 

a)	A message matching the jsonFilename was received from kafka, when a jsonFilename is in the parameters.

b)	A message with the eventType and SerialId was received, when a jsonFilename is NOT in the parameters. The content of the message is not verified.
# Verification plan
As part of the verification process, the following checkpoints will be evaluated and executed as needed:

1)	Validate happy path. Confirm implementation with manual test case.

2)	Verify each parameter passed to the function, 
```
   a)	When valid values are passed, the test case results in a success
   b)	When invalid/incorrect values are passed, the test case results in failure.
```
3)	Verify that optional parameters are accepted without being entered in usage test case.

4)	When specific values are expected in parameters (for example: True/False, Integer, or something else) verify that a range of those values is accepted and when a different value is entered an error is displayed.

5)	When a list is expected in optional parameters (i.e. URI types), perform a test case for each URI type; if not all are tested, document what was tested and what was not.
# Test Results
## Coverage
The following events were tested (01/26/2021), parenthesis indicate the test case that was run:

**Informational Device Events**
1)	DeviceConnected (1172501)
2)	DeviceDisconnected (1172498)
3)	DeviceConnectionDenied (1172253)
4)	SoftwareConfigManifestProcessingCompleted (1173465, 1181875)

**Device Configuration**

1)	SoftwareConfigElementStateChanged (1172223 to 1172228)

**Security**

1)	UserAutenthication (1187139, 1187077, 1187388, 1187404, 1187408)
```diff
- not done yet
```

The following events were NOT tested as of 01/26/2021:

**Informational Device Events**
```
o	DeviceConfigurationElementDeploymentState
```
**Alert**
```
o	ALL
```
**Clinical Action**
```
o	ALL
```
**Device State**
```
o	ALL
```
**Maintenance**
```
o	ALL
```
**UserInteraction**
```
o	ALL
```
**Unhandled**
```
o	ALL
```
## Happy path
``` diff
- Enter the results of happy path testing and compare against manual test cases.
```
TBD
## Parameter testing
### DeviceSerialId
-	Refer to happy path for positive testing.
-	Entered an incorrect serial ID in one of the test cases and ran.

**Result**: Test case update resulted in a failure indicating that a message for the entered serial ID was not found.
### EventType
-	Refer to happy path for positive testing
-	Entered an Invalid EventType named "Anything" and ran a test case

**Result**: An error was displayed indicating that the event "Anything" was not found for the Serial Id.
### jsonFilename
_When jsonFilename exists_

Refer to happy path for positive testing.
The following elements of file UIA_SoftwareCEStateChanged_AllActiveElements.json were modified one at a time (only one mismatch per run) and the test case above was re-run:
-	DeviceID.InfusionProductModelId set to “920”
-	ActiveConfigElementLabel set to “Activ”
-	AlternateConfigElementLabel set to “Alternated”
For ConfigurationElementStatus.ConfigurationElementType = “NeoPcuApp”
-	ConfigurationElementStatus.ConfigurationElementType set to “NEOPCUAPP”
-	ConfigurationElementStatus.InstalledConfigurationElementId set to null
-	ConfigurationElementStatus.PendingConfigurationElementId set to "c7fa7dab-c861-4dc9-a219-e34114c4596d" (Note: This is the value of ConfigurationElementStatus.InstalledConfigurationElementId)
-	ConfigurationElementStatus.AlternateConfigruationElementId set to "c7fa7dab-c861-4dc9-a219-e34114c4596d"
-	ConfigurationElementStatus.InstalledUtcDateTime set to “2020-10-08T20:41:21.8594618Z” (Note: this is one month after expectation)

**Result**:
	Each test case update resulted in a failure indicating that the expected JSON file did not match actual JSON file.

_When jsonFilename does NOT exist_

```diff
- This has not been done
```
A test case was created where the jsonFilename was not existing; the following test cases were executed:
-	EventyType and DeviceSerialId valid, a test case was run such that the EventType was triggered for the DeviceSerialId. 

**Result**: Test case passed.
-	Same test case as first bullet but EventType was modified to a valid EventType that would not be triggered by the actions in the device. 

**Result**: Test case failed as expected.
-	Same test case as first bulled but DeviceSerialId was modified to a value different to that of the device receiving the actions

**Result**: Test case failed as expected.
# Conclusion
The test results above demonstrate the effectiveness of DEPS.VeriyEvent in several events; not all events were validated, refer to coverage section for description of what was validated and what was not validated.
