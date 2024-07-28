# Usage

## Hook-up

### Register your device on &micro;Confy

 - First you need to make a registration at https://uconfy.herokuapp.com
 - Once logged-in to &micro;Confy, click "_Add new device_", and fill the Name and Platform fields. Click Add.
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
 - `$ git clone https://github.com/akos-sereg/esp32-uconfy-component.git`

<details><summary>The result of this step should look like this</summary>

![image](https://user-images.githubusercontent.com/2828285/157319027-301cf867-6e78-46d1-87aa-0cc40ae37928.png)


</details>

### Hook-up &micro;Confy in your project

Add the following line to your CMakeLists.txt file (in root folder of your project), by replacing `your-project-root-folder` with the folder path of your project.
```
set(EXTRA_COMPONENT_DIRS <your-project-root-folder>/components)
```

Insert the following code into your `void app_main()` function:

```C
#include "uconfy.h"

void configs_fetched() {
    printf("Config value for 'foo' is fetched: %s\n", uconfy_get_string_param("foo", "bar"));
}

void wifi_connected() {
    uconfy_fetch_configs(&configs_fetched);

    uconfy_log("Device started, and connected to WIFI");
}

void app_main()
{
    // ...
    // ... 
    // place the following lines to the end of your app_main:
    uconfy_load_from_nvs();
    uconfy_initialize_wifi("{Your-Wifi-SSID}", "{Your-Wifi-Password}", 1, &wifi_connected);
    uconfy_init("{DeviceID}", "{ApiKey}", false);
}
```

The above code snippet will
 - Initialize &micro;Confy
   - initialize NVS store, and load configs if there is any 
   - initialize &micro;Confy-managed wifi, which supports primary/secondary wifi fallbacks
   - initialize deviceId and apiKey, which is required for service authorization
 - When connected to wifi network, it would
   - start fetching configs from uConfy
   - send a log entry
