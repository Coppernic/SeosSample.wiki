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



