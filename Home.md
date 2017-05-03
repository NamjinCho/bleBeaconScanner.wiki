<!-- $theme: default -->

# Bluetooth LE Beacon Scanner

## Index
 1. Overview
 2. Beacon Frames 
 
 	[iBeacon](https://github.com/NamjinCho)<br>
  	[Eddystone - UID](https://github.com/NamjinCho)<br>
  	[Eddystone - URL](https://github.com/NamjinCho)

 3. [How to use](https://github.com/NamjinCho)
 	
 4. Copyright
 
 
 
 
 
  ## Overview
  
> Beacons are one-way transmitters that are used to mark important places and objects. Typically, a beacon is visible to a user's device from a range of a few meters, allowing for highly context-sensitive use cases. Google's beacon platform is designed to make it easy to incorporate these kinds of use cases into your own apps and venues, whether or not you maintain a widely distributed app.<br>
> We provide BLE Beacon Scanner.<br>
>![image](http://postfiles12.naver.net/MjAxNzA0MjhfOSAg/MDAxNDkzMzA2NjIxNDY0.wio6-3SQhN4ri0mBN7JPScIW2zob1In-YrGzedrmkyUg.M4UhO4VjJ8udLr5JsS5l_gCoz6h-uDz3zgbl35ierWwg.JPEG.namjin0729/KakaoTalk_20170411_121313117.jpg?type=w3)


## Beacon Frames
> ### iBeacon Frame
> A scanning application reads the UUID, major number and minor number and references them against a database to get information about the beacon; the beacon itself carries no descriptive information - it requires this external database to be useful. The TX power field is used with the measured signal strength to determine how far away the beacon is from the smart phone. Please note that TxPower must be calibrated on a beacon-by-beacon basis by the user to be accurate.<br>
>![iBeaconFrame](https://developer.mbed.org/media/uploads/mbedAustin/diagramredo.png)
> ### Eddystone Frame
>An Eddystone Beacon is a Bluetooth Low Energy beacon, that means it does all of its data transfer in GAP advertising packets. Eddystone beacons, unlike other beacons, broadcast multiple types of data. Currently Eddystone beacons have 3 frame types (UID, URL, TLM) that will get swapped out periodically. This swapping of frame data allows Eddystone beacons to send many different types of data, thus increasing their usefulness over traditional beacons. Note that the UID frame type provides the same 16Bytes of UUID namespace that iBeacons do and the URL frame type provides the same functionality as a URIBeacon.<br>
>![Eddystone Frame](http://cafeptthumb1.phinf.naver.net/20160825_53/hssw1009_1472091344690UIyKB_PNG/ibeacon-packet.png?type=w740)

## How to use

>### OnLeScan
>You can use 'onLeScan' to detect any beacon from the scanned data.
>```
>    @Override
>      public void onLeScan(final BluetoothDevice newDeivce, final int newRssi,final byte[] newScanRecord) {
> 	ScannedDevice device = ScannedDevice(newDevice, rssi, scanRecord, now);
> 	if(device.getBeacon().getBeaconType == 0 || 1 || 2)
> 		// 0 is  Ibeacon
> 		// 1 is Eddystone - UID
> 		// 2 is Eddystone - URL
>    }
>```
>### Information of Beacon Class
>|  Variable |Description|
>|---|---|
>|  protected int beaconType | this variable means type of beacon ex) beaconType 1 means Eddystone UID Beacon   |
>|  protected String nameSpace | this variable means UID of Eddyston UID when beaconType is 1   |
>|  protected String instance | this variable means Instance of Eddystone UID when beaconType is 1   |
>|  protected String url | this variable means url of Eddystone UID when beaconType is 1 |
</br>
</br>
>|  Method | Description |
>|---|---|
>|  public static Beacon fromScanData (byte[] scanData, int rssi)| Construct an Beacon from a Bluetooth LE packet collected by Android's Bluetooth APIs |
> You can read other information at Our Source Code
## Copyright
> We made this code using Source Code of radiusnetworks.com
 

