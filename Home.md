# &micro;Confy

&micro;Confy is an online service that can be accessed by wifi-enabled microcontroller devices to fetch configs from, or send logs into. Once your microcontroller is integrated with &micro;Confy, you can update your device configuration remotely at any time, without the need of re-deploying your firmware into the device.

https://uconfy.herokuapp.com/

## Purpose of &micro;Confy

I started to play around with esp32 based devices a couple of years ago (eg. [hobby projects](https://www.hackster.io/akossereg)), and I realized that from time to time, I need to upgrade them to adjust static parameters. 

Eg. **Wifi credentials**: I built a CO2 sensor, and I want to use it in different places (wifi zones), so before moving to another location, I need to attach it to my computer via USB, open the esp32 project in IDE, update the hardcoded SSID/Password, then deploy it to the device.

Eg2. **PIN code**: I built a keypad-based immobiliser for my car, and from time to time I would like to rotate the hardcoded PIN code. In order to do that, I need to disassemble the device from my car, connect it to my laptop, lookup my esp32 project, update the hardcoded PIN, then deploy, and assemble it back to the car.

I thought it would be better if these devices were connected to an IoT hub, where I can configure. I looked up the internet to find such a solution, but I did not find anything like that. Most IoT hubs are working in one direction (device sends data, like ThingSpeak or Azure IoT), but in my case I wanted the device to be able to pull data from a public IoT service.

So I created &micro;Confy

## About this repository

This component (esp32-uconfy-component) is an integration point with &micro;Confy for ESP32 (Espressif) devices. 

## Status of this project

This is an experimental hobby project, and I am the only developer who maintains this thing. I find it useful for my esp32 projects, and I keep adding features that are suitable for my use-cases. 

I am happy to receive feature requests, so drop me a message if you miss something.

## Resources

[API Documentation (library)](https://github.com/akos-sereg/esp32-uconfy-component/wiki/API-Documentation-(library))

[Usage](https://github.com/akos-sereg/esp32-uconfy-component/wiki/Usage)
