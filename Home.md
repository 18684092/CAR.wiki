# CAR Version 2
Only a few test scripts are currently within repo - actual CAR code is held back and **not** made public.

## Hardware

## LILYGO® TTGO T-SIM7000G Module ESP32-WROVER-B Chip
 - WiFi 
 - Bluetooth
 - LTE
 - GPS
 - 18560 Battery Holder 
 - Solar Charge Development Board

### Top Side
<img src="https://github.com/18684092/CAR/blob/main/WikiFiles/SIM7000G-ESP32-TOP.jpg" width="640" alt="Circuit Board Top">
<br>

### Bottom Side
<img src="https://github.com/18684092/CAR/blob/main/WikiFiles/SIM7000G-ESP32-BOT.jpg" width="640" alt="Circuit Board Top">
<br>
<hr>

## Software - MicroPython Flow
### High-level program flow (Initialisation and Setup)
<img src="https://github.com/18684092/CAR/blob/main/WikiFiles/CAR1.drawio.png" alt="Flow Diagram 1">
<hr>

### High-level program flow (Main Loop)
<img src="https://github.com/18684092/CAR/blob/main/WikiFiles/CAR2.drawio.png" alt="Flow Diagram 2">
<hr>

### High-level program flow (Timer Loop)
<img src="https://github.com/18684092/CAR/blob/main/WikiFiles/CAR3.drawio.png" alt="Flow Diagram 3">
<hr>

## GPS Related
- [HDOP, VDOP and PDOP](https://gisgeography.com/gps-accuracy-hdop-pdop-gdop-multipath/)
- [How GPS Receivers Work](https://gisgeography.com/trilateration-triangulation-gps/)
- [GPS Selective Availability](https://gisgeography.com/selective-availability-gps/)
- [Error Analysis](https://en.wikipedia.org/wiki/Error_analysis_for_the_Global_Positioning_System)
- [Dilution Of Precision](https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))

### Getting a GPS Fix had intermittent problems 
The initial code used *example* code to test for a GPS fix such as:
```
# Get positioning data
raw = gsm.atcmd('AT+CGNSINF', printable=True)
string = raw.split(',')
if (int(string[1]) == 1):
    # Then GPS connected and values recieved
    yy=string[2][:4]
    mm=string[2][4:6]
    dd=string[2][6:8]
    h=string[2][8:10]
    m=string[2][10:12]
    s=string[2][12:]
    lat=string[3]
    lon=string[4]   
```
...which relies upon the `AT+CGNSINF` command returning something sensible and that it also returns the expected number of parameters and in addition to this it also expects Python to be able to cast the string into an integer. This code failed intermittently. 

It has been replaced by returning a dictionary of parsed values `gpsD = gpsToDict(raw)` and testing for errors, quality and whether the SIM7000G thinks there is a fix within a loop.

This method tests for the GNSS_RUN_STATUS, FIX_STATUS, UTC_DATE_TIME for correctness, as well as DOP quality. It is also possible to check for C/N0 (carrier-to-noise density). UTC_DATE_TIME correctness is checked when the raw data is parsed within the `gpsFormat.py` module and could easily be updated to double check yyyy/mm/dd/hh with current time set in the RTC via NTP each day.

```
# Get positioning data
fixed = False
while not fixed:
    time.sleep(1)
    raw = gsm.atcmd('AT+CGNSINF', printable=True)
    gpsD = gpsToDict(raw)

    fix = gpsD['FIX_STATUS']
    gnss = gpsD['GNSS_RUN_STATUS']
    meanDOP = gpsD['MEAN_DOP_RATING']

    quality = meanDOP in ACCEPTED_DOPS
    satFix = gnss == "1" and fix == "1"
    error = gpsD['ERROR']
    fixed = quality and satFix and not error

# We have a good fix on position
lat = gpsD['LATITUDE']
lon = gpsD['LONGITUDE']
yy = gpsD['YEAR']
mm = gpsD['MONTH']
...
```

## Known Problems
- Flashing of the LEDs is not correct - toggling happens with intermittent on/off lengths - think this is caused by blocking functions (like `time.sleep`). Sleep can be replaced by a custom pause function that compares *time start* with *time start + delay*. **[edit: that is not the way to go. It is better though. More thought required.]**
- Only *call_robot* state is sent - no GPS data - code is commented out