***

> THIS PAGE IS DEPRECATED. CAPPUCCINO NOW SUPPORTS OPENJDK

***



Cappuccino needs the Sun's JDK for the cross platform build tools. Using OpenJDK *won't* work. This page will quickly describe how to achieve a temporary installation of Sun's JDK without breaking your old one.

## Get the Sun's JDK
First of all download the archive from [[here|https://cds.sun.com/is-bin/INTERSHOP.enfinity/WFS/CDS-CDS_Developer-Site/en_US/-/USD/ViewProductDetail-Start?ProductRef=jdk-6u23-oth-JPR@CDS-CDS_Developer]].

Then rename it and put it in opt :

    # mv jdk*.bin /opt/jdk_sun.bin

## Installation
Then run the bin and follow instruction

    # chmod u+x jdk_sun.bin ; ./jdk_sun.bin

It will uncompress it in ```opt``` as something like ```jdk1.6.0_23```

## Configuration
Finally export some variables:

    # export PATH="/opt/jdk1.6.0_23/bin:$PATH"; export JAVA_HOME=/opt/jdk1.6.0_23

you are done. to use your old version, just remove the ```JAVA_HOME``` variable and remove ```/opt/bin/jdk1.6.0_23``` from your ```PATH```.