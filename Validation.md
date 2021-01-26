# DEPS.VerifyEvent
## ---Validate happy path. Confirm implementation with manual test case.
TBD

## ---Verify each parameter passed to the function, when invalid/incorrect test cases that use it result in failure.
### EVENTTYPE
	Entered an unexisting EventType named "Anything" and ran a test case
Result:
	An error was displayed indicating that the event "Anything" was not found for the Serial Id.
### MISMATCHING FILES:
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
Result:
	Each test case update resulted in a failure indicating that the expected JSON file did not match actual JSON file.

### DEVICESERIALID:
	Entered a constant and incorrect serial ID in one of the test cases and ran.
Result: 
	Test case update resulted in a failure indicating that a message for the entered serial ID was not found.
## ---Verify that optional parameters are accepted without being entered in usage test case.
Not Applicable
## ---When specific values are expected in parameters (for example: True/False, Integer, or something else) verify that a range of those values is accepted and when a different value is entered an error is displayed.
Not applicable
## ---When a list is expected in optional parameters (i.e. URI types), perform a test case for each URI type; if not all are tested, document what was tested and what was not.
### The following events were tested (01/26/2021), parenthesis indicate the test case that was run:
#### *Informational Device Events
DeviceConnected (1172501)
DeviceDisconnected (1172498)
DeviceConnectionDenied (1172253)
SoftwareConfigManifestProcessingCompleted (1173465, 1181875)
#### *Device Configuration
SoftwareConfigElementStateChanged (1172223 to 1172228)
#### *Security
UserAutenthication (1187139, 1187077, 1187388, 1187404, 1187408)
### The following events were NOT tested as of 01/26/2021:
#### *Informational Device Events
DeviceConfigurationElementDeploymentState
#### *Alert
ALL
#### *Clinical Action
ALL
#### *Device State
ALL
#### *Maintenance
ALL
#### *UserInteraction
ALL
#### *Unhandled
ALL
## ---Document all test performed
See above
## ---Export documentation and verify its readability.
To be completed if needed
## ---Complete validation report as developer
To be completed if needed
## ---If updating an existing keyword, execute all test cases using the keyword to ensure no negative effect in the rest of the test cases.
All test cases were re-executed after keyword update
## ---Create PR and merge when approved 
To be done at a later time.