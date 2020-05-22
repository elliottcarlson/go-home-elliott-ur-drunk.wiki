# Official BACTrack Android SDK API Reference

SDK Download: https://developer.bactrack.com/downloads

API Reference (this page): https://developer.bactrack.com/documentation#android-bactrack-api

## Constructor

```public BACtrackAPI(Context context, final BACtrackAPICallbacks bacTrackAPICallbacks, String apiKey)```

## Methods

| Methods   | Description |
| --- | --- |
| public void connectToNearestBreathalyzer()  | Connect to the nearest BACtrack device. |
| public void connectToNearestBreathalyzerWithTimeout() | Connect to the nearest BACtrack device. |
| public void startScan() | Scans for BACtracks within range. Continues until stopScan() is called |
| public void connectToDevice(BACtrackAPI.b breathalyzer) | ALTERNATE use case for connecting to a BACtrack device. Use arraylist returned in stopScan to get BACtrack device. |
| public ArrayList<BACtrackAPI.b> stopScan() | Stop scanning and return array of breathalyzers found. |
| public void disconnect() | Disconnect from the currently-connected BACtrack device. |
| public boolean startCountdown() | Start BACtrack countdown to take a BAC test. |
| public boolean getBreathalyzerBatteryVoltage() | Request the device's battery voltage. Will trigger BACtrackBatteryVoltage and BACtrackBatteryLevel on successful read. |

## Callback

| Methods   | Description |
| --- | --- |
| void BACtrackAPIKeyDeclined(String errorMessage) | Called if the passed in API Key is not valid. |
| void BACtrackAPIKeyAuthorized() | Called if the passed in API Key is valid. |
| void BACtrackConnected(BACTrackDeviceType bacTrackDeviceType) | Called after the BACtrack is connected and services are discovered. |
| void BACtrackDidConnect(String s) | Called after the BACtrack is connected but before services are discovered. |
| void BACtrackDisconnected() | Called when the BACtrack disconnects from the Android device. |
| void BACtrackConnectionTimeout() | Called if the connection to the BACtrack times out. |
| void BACtrackFoundBreathalyzer(BACtrackAPI.b BACtrackDevice) | Called whenever a BACtrack device is found while scanning for a device. |
| void BACtrackCountdown(int currentCountdownCount) | Called when the BACtrack is counting down to the "Blow Now" state. currentCountdownCount is the estimated time until BACtrackStart() is called. |
| void BACtrackStart() | Called when the device wants the user to start blowing. |
| void BACtrackBlow() | Tell the user to keep blowing. |
| void BACtrackAnalyzing() | Called while the BACtrack is analyzing the blow results. |
| void BACtrackResults(float measuredBac) | Called when the BACtrack is finished analyzing the blow results. |
| void BACtrackFirmwareVersion(String version) | Called when the BACtrack responds with its firmware version. |
| void BACtrackSerial(String serialHex) | Called when the BACtrack responds with its serial number. |
| void BACtrackUseCount(int useCount) | Called when the BACtrack responds with the use count. |
| void BACtrackFoundBreathalyzer(BluetoothDevice breathalyzer) | Called whenever a BACtrack device is found while scanning for a device. |
| void BACtrackBatteryVoltage(float voltage) | Called when the BACtrack responds with its battery voltage. |
| void BACtrackBatteryLevel(int level) | Called when the BACtrack responds with its battery level. 0 is low (needs to be charged). 1 is medium, >=2 is high. |
| void BACtrackError(int errorCode) | Called when an error occurs. The code of the error. Codes can be looked up in Constants/ControlBytes * prefixed by "ERROR_". |
