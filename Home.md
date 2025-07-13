Welcome to the OHS-2025 wiki!

https://www.hackster.io/00legendary/open-hardware-summit-badge-2025-941ee3

![OHS 2025 Badge Patch (Yellow/Pink)](https://hackster.imgix.net/uploads/attachments/1846372/_cZaAeBlaLR.blob?auto=compress%2Cformat&w=900&h=675&fit=min)

![Red: +5v [5v]  Blue: Ground [Gnd]  Green: LED Data [D7]  Yellow: SCL [D5]  Purple: SDA [D4]  Cyan: GPIO2 [D2]  Orange: GPIO1 [D1]](https://hackster.imgix.net/uploads/attachments/1846512/oshw_badge_FgeLiNNavG.PNG?auto=compress%2Cformat&w=740&h=555&fit=max)

![NeoPixel sewable PCB](https://hackster.imgix.net/uploads/attachments/1846642/20250507_074604_6z2dRxdFZv.jpg?auto=compress%2Cformat&w=740&h=555&fit=max)

![ESP32-C3 & SAO positions](https://hackster.imgix.net/uploads/attachments/1846664/untitled_design_(4)_m4ZSNwv65a.png?auto=compress%2Cformat&w=1280&h=960&fit=max)


== MicroPython Sample Code ==

<pre>
# Basic blinky for Ki BADGE / HOPE

from machine import Pin, PWM
from time import sleep_ms
import neopixel

# SPI sda:20, scl:21

# i2c
# 0x36 Battery Sensor https://www.analog.com/media/en/technical-documentation/data-sheets/max17048-max17049.pdf
# 0x53, 0x57 NFC https://www.st.com/resource/en/datasheet/st25dv04k.pdf
# 0x58 Air Quality https://sensirion.com/media/documents/984E0DD5/61644B8B/Sensirion_Gas_Sensors_Datasheet_SGP30.pdf

#sw0 = Pin(19, Pin.IN)
#sw1 = Pin(18, Pin.IN)
sw2 = Pin(10, Pin.IN, Pin.PULL_UP)
sw3 = Pin(9, Pin.IN)

# https://www.everlight.com/wp-content/plugins/ItemRelationship/product_files/pdf/DMO-0000004-IRM-H6XX-TR2_Series_Datasheet_V4.pdf
irRx = Pin(3, Pin.IN)
# https://www.vishay.com/docs/83397/vsmy1850.pdf
irTx = Pin(2, Pin.OUT)

haptic = Pin(13, Pin.OUT)

led = PWM(Pin(13), duty=32)

sleep_ms(100)
led.duty(8)
sleep_ms(200)
led.duty(32)
sleep_ms(100)
led.duty(0)

data_pin = Pin(8, Pin.OUT)
np = neopixel.NeoPixel(data_pin,16)

np.fill((0,16,0))
np.write()
</pre>