HID iCLASS/SEOS reader integration
==================================

ID Platform
-----------

### Introduction
The HID SE3210 reader is integrated in the ID platform.

### The libraries

Coppernic uses a Maven repository to provide libraries.

In the build.gradle, at project level, add the following line:

```groovy
allprojects {
    repositories {                
        maven { url 'https://artifactory.coppernic.fr/artifactory/libs-release'}
    }
}
```

### The basics

#### Power management

##### Libraries
CpcCore is the library responsible for power management.

In your build.gradle file, at module level, add the following lines:

```groovy
compile 'fr.coppernic.sdk.core:CpcCore:1.1.1'
```

##### Power on/off reader

First, implement PowerListener interface:

```groovy
    @Override
    public void onPowerUp(CpcResult.RESULT result, Peripheral peripheral) {

    }

    @Override
    public void onPowerDown(CpcResult.RESULT result, Peripheral peripheral) {

    }
```

When you need to power on, you need to call:

```groovy
IdPlatformPeripheral.RFID.on(context);
```

When you need to power off, you need to call:

```groovy
IdPlatformPeripheral.RFID.off(context);
```
You will be notfiied of the en dof the operations in onPowerUp and onPowerDown methods.

#### Reader

##### Libraries

CpcHidIClassProx is the library responsible for reader management

In your build.gradle file, at module level, add the following line:

```groovy
compile 'fr.coppernic.sdk.hid.iclassProx:CpcHidIClassProx:dev'
```

##### Create reader object

First declare reader object:

```groovy
private Reader reader;
```

Second, obtain instance:

```groovy
Reader.getInstance(context, new InstanceListener<Reader>() {
            @Override
            public void onCreated(Reader instance) {
                reader = instance;
            }

            @Override
            public void onDisposed(Reader instance) {
                Log.d(TAG, "onDisposed");
            }
        });
```

##### Open reader

Serial port used for IF platform is /dev/ttyHSL0

```groovy
ErrorCodes res = reader.open(serialPortName, BaudRate.B9600);        
```

Next step, the autonomous mode must be stopped:

```groovy
SystemClock.sleep(1000);
res = reader.samCommandSuspendAutonomousMode();
```

Reader is now ready to operate.

#### Get Facility code and card number

First, set the desired protocol for card detection: 

```groovy
Card card = new Card();
FrameProtocol[] frameProtocolList = new FrameProtocol[3];
frameProtocolList[0] = FrameProtocol.PICO15693;
frameProtocolList[1] = FrameProtocol.ISO14443A;
frameProtocolList[2] = FrameProtocol.ISO15693;
```

Next, search for card:

```groovy
ErrorCodes er = reader.samCommandScanFieldForCard(frameProtocolList, card);

if (er != ErrorCodes.ER_OK) {
    // TODO handle error
}

er = reader.getCardNumber(card);

if (er == ErrorCodes.ER_OK) {
    // FC
    /*card.getFacilityCode()*/
    // CN
    /*card.getCardNumber()*/
} else {
    // TODO handle error
}
```


