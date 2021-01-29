
# Summary/Purpose
```
_Enter a description of the keyword; what it is? What is the purpose?_

The DEPS.VerifyEvent reads kafka messages and compares against an expected response
```
# Definition
```
Enter a quick definition of the keyword and the manual steps to follow
The DEPS.VerifyEvent keyword compares a preset JSON file against information received from kafka; the keyword mimics the following manual steps:

| Manual steps | Auto Steps |
| --- | --- |
| Create the eventType | Send Event Type (via a different keyword) |
| Capture eventType from Kafka | Keyword captures the event response for the deviceId |
| Verify content of response against protobuff | Keyword compares the event response against a JSON file in the system |
```

# Revision
```
| Date | Author | Comments |
| --- | --- |
| 29Sep2021 | Victor Walle | Initial Version of Document |
```
# Inputs
```
_Describe the inputs to the keyword_

The inputs to DEPS.VerifyEvent are deviceSerialId (required), eventType (required), and jsonFilename (optional)

**deviceSerialId** is the serial ID of the target device.

**eventType** is the expected event of the message

**jsonFilename** contains the expected message to be verified from Kafka for DEP; the content of the jsonFilename depends on the event type. jsonFilename is an optional parameter.

The possible values of eventType are:

// \*\*\* Informational Device Events \*\*\*

1. DeviceConnected
2. DeviceDisconnected
3. DeviceConnectionDenied
4. DeviceConfigurationElementDeploymentState
5. SoftwareConfigManifestProcessingCompleted

\*\*\* Alert \*\*\*

1. AlertAcknowledged
2. AlertCleared
3. AlertTriggered
4. AlertUnacknowledged

\*\*\* Device Configuration \*\*\*

1. SoftwareConfigElementStateChanged

\*\*\* Clinical Action \*\*\*

1. CareTypeSessionChanged
2. OperatorSessionChanged
3. PatientSessionChanged

\*\*\* Device State \*\*\*

1. BatteryStatus
2. ModuleAttached
3. ModuleDetached
4. ModuleDisabled
5. OperatingModeChanged

\*\*\* Security \*\*\*

1. UserAuthentication

\*\*\* Maintenance \*\*\*

1. MaintenanceDataReceived
2. DevicePostResultsDataReceived
3. LvpPostResultsDataReceived

\*\*\* UserInteraction \*\*\*

1. ModuleDoorOperated
2. ModuleKeyPressed
3. DeviceKeyPressed

\*\*\* Unhandled \*\*\*

1. UnhandledDeviceEvent
```
# Outputs
```
_Describe the outputs of the keyword_

DEPS.VerifyEvent provides a Boolean that indicates whether

1. A message matching the jsonFilename was received from kafka, when a jsonFilename is in the parameters.
2. A message with the eventType and SerialId was received, when a jsonFilename is NOT in the parameters. The content of the message is not verified.
```
# Verification plan
```
As part of the verification process, the following checkpoints will be evaluated and executed as needed:

- Validate happy path. Confirm implementation with manual test case.
- Verify each parameter passed to the function,
  - When valid values are passed, the test case results in a success
  - When invalid/incorrect values are passed, the test case results in failure.
- Verify that optional parameters are accepted without being entered in usage test case.
- When specific values are expected in parameters (for example: True/False, Integer, or something else) verify that a range of those values is accepted and when a different value is entered an error is displayed.
- When a list is expected in optional parameters (i.e. URI types), perform a test case for each URI type; if not all are tested, document what was tested and what was not.
```
# Test Results

## Coverage
```
_Document what is tested and what is NOT tested_

The following events were tested (01/26/2021), parenthesis indicate the test case that was run:

- Informational Device Events
  - DeviceConnected (1172501)
  - DeviceDisconnected (1172498)
  - DeviceConnectionDenied (1172253)
  - SoftwareConfigManifestProcessingCompleted (1173465, 1181875)
- Device Configuration
  - SoftwareConfigElementStateChanged (1172223 to 1172228)
- Security
  - UserAutenthication (1187139, 1187077, 1187388, 1187404, 1187408)

The following events were NOT tested as of 01/26/2021:

- Informational Device Events
  - DeviceConfigurationElementDeploymentState
- Alert
  - ALL
- Clinical Action
  - ALL
- Device State
  - ALL
- Maintenance
  - ALL
- UserInteraction
  - ALL
- Unhandled
  - ALL
```
## Happy path
```
_Enter the results of happy path testing and compare against manual test cases._

TBD
```
## Parameter testing
```
_Enter the results of parameter testing; each parameter is third header; describe how it was tested and the results of testing; during testing, ensure that (1) valid and invalid values are documented in testing; optional parameters are tested, conditions are tested (i.e. true/false, integer, etc),_

### DeviceSerialId

- Refer to happy path for positive testing.
- Entered an incorrect serial ID in one of the test cases and ran.
 Result: Test case update resulted in a failure indicating that a message for the entered serial ID was not found.

### EventType

- Refer to happy path for positive testing
- Entered an Invalid EventType named &quot;Anything&quot; and ran a test case
 Result: An error was displayed indicating that the event &quot;Anything&quot; was not found for the Serial Id.

### jsonFilename

#### When jsonFilename exists

Refer to happy path for positive testing.

The following elements of file UIA\_SoftwareCEStateChanged\_AllActiveElements.json were modified one at a time (only one mismatch per run) and the test case above was re-run:

- DeviceID.InfusionProductModelId set to &quot;920&quot;
- ActiveConfigElementLabel set to &quot;Activ&quot;
- AlternateConfigElementLabel set to &quot;Alternated&quot;

For ConfigurationElementStatus.ConfigurationElementType = &quot;NeoPcuApp&quot;

- ConfigurationElementStatus.ConfigurationElementType set to &quot;NEOPCUAPP&quot;
- ConfigurationElementStatus.InstalledConfigurationElementId set to null
- ConfigurationElementStatus.PendingConfigurationElementId set to &quot;c7fa7dab-c861-4dc9-a219-e34114c4596d&quot; (Note: This is the value of ConfigurationElementStatus.InstalledConfigurationElementId)
- ConfigurationElementStatus.AlternateConfigruationElementId set to &quot;c7fa7dab-c861-4dc9-a219-e34114c4596d&quot;
- ConfigurationElementStatus.InstalledUtcDateTime set to &quot;2020-10-08T20:41:21.8594618Z&quot; (Note: this is one month after expectation)

Result:

Each test case update resulted in a failure indicating that the expected JSON file did not match actual JSON file.

#### When jsonFilename does NOT exist

A test case was created where the jsonFilename was not existing; the following test cases were executed:

- EventyType and DeviceSerialId valid, a test case was run such that the EventType was triggered for the DeviceSerialId.
 Result: Test case passed.
- Same test case as first bullet but EventType was modified to a valid EventType that would not be triggered by the actions in the device.
 Result: Test case failed.
- Same test case as first bulled but DeviceSerialId was modified to a value different to that of the device receiving the actions
 Result: Test case failed.
```

# Test cases run
```
Enter a list of test cases that were run during validation.
The following list includes all the test cases that were run during validation; the list does not include ALL test cases that use the keyword, only those that were available at the time of validation 
| EventType | ID |
| --- | --- |
| DeviceConnectionDenied | 1171703 |
| SoftwareConfigElementStateChanged | 1172223 to 1172228 |
| DeviceConnectionDenied | 1172253 |
| DeviceDisconnected | 1172498 |
| DeviceConnected | 1172501 |
| SoftwareConfigManifestProcessingCompleted | 1173465, 1181875 |
| UserAuthentication | 1187039, 1187077, 1187388, 1187404, 1187408 |
```
# Conclusion
```
_Write a conclusion of the test; indicate if the purpose was met; reinstate whether or not the keyword has been fully or partially validated._

The test results above demonstrate a partial validation of the DEPS.VeriyEvent; refer to coverage section for description of what was validated and what was not validated.
```