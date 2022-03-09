# API Docs

## Initialization

 - `uconfy_load_from_nvs()`: this function will initialize your esp32 device's NVS store. If it is not the first time your device runs, and your device pulled configs from &micro;Confy service in an earlier run, those configs will be stored in NVS and will be loaded when you call this method. Once this call is completed, you can expect `uconfy_get_string_param(char *name, char *fallback)` calls to not return with fallback value, but they will give you the parameters you stored on the online dashboard.

 - `uconfy_initialize_wifi(char *ssid, char *pwd, int allow_wifi_override, void (*wifi_connected_callback)())`: initialize &micro;Confy managed wifi connection. <br/><br/>
If you call this function with `allow_wifi_override` set to 0, it is the same as if you just connected to wifi with standard library functions. <br/><br/>
However, if `allow_wifi_override` is set to 1, you will allow the library to use different wifi credentials than the one you provided in arguments (`ssid`/`pwd`). The function will look for a stored &micro;Confy parameter `primary_wifi` and use it as SSID, and `primary_pwd` as the network's password. In case of connection failure, it would fall back to a secondary network, identified by `fback_wifi`/`fback_pwd` &micro;Confy configs.<br/><br/>
This mechanism allows you dynamically configure WIFI zones (primary and secondary) on the online dashboard.

 - `uconfy_init(char *deviceId, char *apiKey)`: configure deviceId and apiKey. These parameters will be used by `uconfy_flush_logs()` and `uconfy_fetch_configs()` calls, to make sure that server can authorize the requests that are coming from your device.