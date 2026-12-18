# CSS Electronics

Open source tools, SDKs and integrations for our [CAN bus hardware](https://www.csselectronics.com/pages/can-bus-hardware-products): The [CANedge](https://www.csselectronics.com/pages/can-bus-hardware-products#can-loggers-canedge) data loggers, the [CANsub](https://www.csselectronics.com/pages/can-bus-hardware-products#can-interfaces) interfaces and the [CANmod](https://www.csselectronics.com/pages/can-bus-hardware-products#sensor-to-can) sensor-to-CAN modules. Questions and feedback are very welcome: Open an issue in the repo or [contact us](https://www.csselectronics.com/pages/contact-us).

![CANedge, CANsub and CANmod](https://www.csselectronics.com/cdn/shop/files/canedge-cansub-canmod-can-bus-products-github.jpg)

## CANedge

CAN/LIN data loggers with SD card and optional WiFi, LTE, GPS: [CANedge1](https://www.csselectronics.com/products/can-logger-sd-canedge1), [CANedge2](https://www.csselectronics.com/products/can-bus-data-logger-wifi-canedge2), [CANedge3](https://www.csselectronics.com/products/can-bus-data-logger-4g-lte-canedge3-gnss)

| Repository | Description |
|---|---|
| [canedge-ai-skills](https://github.com/CSS-Electronics/canedge-ai-skills) | Claude Code skills for CANedge configuration and data analysis |
| [canedge-mdftoparquet-automation](https://github.com/CSS-Electronics/canedge-mdftoparquet-automation) | Automate DBC decoding of CANedge data to Parquet in the cloud |
| [canedge-azure-cloud-terraform](https://github.com/CSS-Electronics/canedge-azure-cloud-terraform) | Deploy CANedge data processing on Azure with Terraform |
| [canedge-google-cloud-terraform](https://github.com/CSS-Electronics/canedge-google-cloud-terraform) | Deploy CANedge data processing on Google Cloud with Terraform |
| [canedge-ccp-xcp](https://github.com/CSS-Electronics/canedge-ccp-xcp) | Create CANedge transmit lists and DBC files from an XCP A2L file |
| [canedge_manager](https://github.com/CSS-Electronics/canedge_manager) | Over-the-air CANedge configuration and firmware updates via S3 |
| [cancloud](https://github.com/CSS-Electronics/cancloud) | CANcloud: Open source telematics platform for the CANedge |
| [config-editor](https://github.com/CSS-Electronics/config-editor) | Simple configuration editor for the CANedge and CANmod |
| [config-editor-base](https://github.com/CSS-Electronics/config-editor-base) | Base module of the configuration editor |
| [config-editor-tools](https://github.com/CSS-Electronics/config-editor-tools) | Optional tools for building custom configuration editors |
| [rjsf-tabs](https://github.com/CSS-Electronics/rjsf-tabs) | Tab structure for react-jsonschema-form |

## CANsub

2-4 x CAN FD interfaces with USB and Ethernet for live data: [CANsub.2](https://www.csselectronics.com/products/can-fd-usb-interface-ethernet-cansub-2), [CANsub.4](https://www.csselectronics.com/products/can-bus-interface-usb-ethernet-cansub-4)

| Repository | Description |
|---|---|
| [python-can-cansub](https://github.com/CSS-Electronics/python-can-cansub) | python-can integration for the CANsub |
| [js-sdk-cansub](https://github.com/CSS-Electronics/js-sdk-cansub) | JavaScript/TypeScript SDK for the CANsub, incl. example web apps |
| [c-cpp-sdk-cansub](https://github.com/CSS-Electronics/c-cpp-sdk-cansub) | C/C++ SDK for the CANsub, incl. bindings for other languages |
| [qt-cansub](https://github.com/CSS-Electronics/qt-cansub) | Qt 5/6 QSerialBus plugin for the CANsub |
| [rp1210-cansub](https://github.com/CSS-Electronics/rp1210-cansub) | RP1210 driver (Windows DLL) for the CANsub, incl. J1939 support |
| [plotjuggler-cansub](https://github.com/CSS-Electronics/plotjuggler-cansub) | PlotJuggler plugin: stream live, DBC-decoded CAN data from the CANsub |
| [grafana-cansub](https://github.com/CSS-Electronics/grafana-cansub) | Stream live, DBC-decoded CAN signals from the CANsub into Grafana |
| [can-bus-reverse-engineering-skills](https://github.com/CSS-Electronics/can-bus-reverse-engineering-skills) | Claude Code skills for reverse engineering CAN signals to DBC |

## CANmod

Sensor-to-CAN modules: [CANmod.gps](https://www.csselectronics.com/products/gps-to-can-bus-gnss-imu), [CANmod.input](https://www.csselectronics.com/products/analog-to-can-bus-digital-pulse), [CANmod.temp](https://www.csselectronics.com/products/thermocouple-to-can-bus), [CANmod.router](https://www.csselectronics.com/products/4x-can-bus-router-fd-converter-gateway-usb)

| Repository | Description |
|---|---|
| [python-can-csscan-serial](https://github.com/CSS-Electronics/python-can-csscan-serial) | python-can integration for the CANmod |
| [python-can-csscan-mux](https://github.com/CSS-Electronics/python-can-csscan-mux) | python-can mux/demux of CAN data for the CANmod.router |

## Other

| Repository | Description |
|---|---|
| [vehicle-can-dbc-files](https://github.com/CSS-Electronics/vehicle-can-dbc-files) | DBC files and UDS/OBD2 request lists for 800+ cars, also in our [vehicle DBC lookup](https://www.csselectronics.com/pages/vehicle-dbc-file-lookup) |
