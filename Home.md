Welcome to the ESP32_YaskawaV1000 wiki!

**WARNING: When working with high voltages like the ones referenced in this project is potentially life threatening. If you choose to attempt the things described in this project you are doing so at your own risk.**

The ESP32 board used for this project can be found at:
[ESP32 Board](https://www.amazon.com/gp/product/B07DKD79Y9/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)

The Max485 Board used in this project can be found at:
[Max485 Board](https://www.amazon.com/MAX485-Module-RS-485-Instrument-Interface/dp/B01FDD52Y2/ref=sr_1_2?keywords=max485&qid=1560953925&s=electronics&sr=1-2)

The Yaskawa V1000 is a piece of industrial equipment and can be sourced from various distributors and online resources.
Use caution in the event that you purchase a refurbished unit, as these units don't often die of natural causes.

The start of this project stemmed from [WiFi-Kit-32-NTP-Clock](https://www.instructables.com/id/WiFi-Kit-32-NTP-Clock/)

Max485 controls were based off of this [Video](https://www.youtube.com/watch?v=NJAXs3T4NRg)
In this Video he recommends bonding the read enable and write enable pins which i'm not 100% sure will function as we want when it comes time to capture the response from our VFD, but for the purposes of commanding the VFD it will work.

The OLED library used was [This One](https://github.com/olikraus/u8g2)