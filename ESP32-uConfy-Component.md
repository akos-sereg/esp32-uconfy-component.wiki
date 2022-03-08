# uConfy

uConfy is an online service that can be accessed by wifi-enabled microcontroller devices to fetch configs from, or send logs into. Once your microcontroller is integrated with uConfy, you can update your device configuration at any time, and also you can see its logs and activity on an online dashboard.

## Example

As an example, here is a screenshot of a registered device that is being used to measure CO2 level. The device sends data to Thingspeak, but its also integrated with uConfy so we can see its logs.

![image](https://user-images.githubusercontent.com/2828285/157316232-b3a47640-d5ea-4f4a-9173-59a7ea02d71e.png)


## About this repository

This component (esp32-uconfy-component) is an integration point with uConfy for ESP32 (Espressif) devices.

## Usage

### Register your device on uConfy

 - First you need to make a registration at https://uconfy.herokuapp.com
 - Once logged-in to uConfy, click "_Add new device_", and fill the Name and Platform fields. Click Add.
 - Your device should appear in the list

<details><summary>The result of this step should look like this</summary>

![image](https://user-images.githubusercontent.com/2828285/157317879-c733f891-164e-4412-aa03-0796b7fc3192.png)

</details>



### Get your `Device ID` and `API Key`

You will need these parameters when calling `uconfy_init` from your esp32 app.

 - Click "_Configure_" button on your device's card
 - Navigate to "_Access_" tab to see Device ID and API Key

<details><summary>The result of this step should look like this</summary>

![image](https://user-images.githubusercontent.com/2828285/157318002-40a8bbfc-541e-4fc4-9871-49aadd2cd8ed.png)

</details>

### Add this component to your ESP32 sources

 - Make sure that `components `folder exists in the root of your project
 - `$ cd components`
 - `$ git checkout https://github.com/akos-sereg/esp32-uconfy-component.git`

<details><summary>The result of this step should look like this</summary>

![image](https://user-images.githubusercontent.com/2828285/157319027-301cf867-6e78-46d1-87aa-0cc40ae37928.png)


</details>

### Hook up uConfy in your project

Insert the following code into your `void app_main()` function:

```C
void configs_fetched() {
    printf("Config value for 'foo' is fetched: %s\n", uconfy_get_string_param("foo", "bar"));
}

void wifi_connected() {
    uconfy_fetch_configs(&configs_fetched);

    uconfy_log("Device started, and connected to WIFI");
    uconfy_flush_logs();
}

void app_main()
{
    // ...
    // ... 
    // place the following lines to the end of your app_main:
    uconfy_load_from_nvs();
    uconfy_initialize_wifi("{Your-Wifi-SSID}", "{Your-Wifi-Password}", &wifi_connected);
    uconfy_init("{DeviceID}", "{ApiKey}");
}
```

The above code snippet will
 - Initialize uConfy: set deviceId and apiKey, uConfy managed wifi connection
 - When connected to wifi network, it would
   - start fetching configs from uConfy
   - stores a log entry in device memory, then flush it to uConfy
