# How to set up Azure IoT
## Overview
This article explains how to set up Azure IoT - both on the device side and the cloud side. The following topics will be discussed:
1. [Set up Azure IoT Hub](#Set-up-Azure-IoT-Hub)
2. [Set up Azure IoT Edge Runtime on the device](#Set-up-Azure-IoT-Edge-Runtime-on-the-device)
3. [Build Azure IoT SDK](#Build-Azure-IoT-SDK)
4. [Send data from the device to the cloud](#Send-data-from-the-device-to-the-cloud)

## Set up Azure IoT Hub
### Account setup
1. Go to [portal.azure.com](https://portal.azure.com)
2. It will direct you to a log in screen, so log in or sign up for an account if needed
3. Once you are logged in, you will see a welcome screen like this:
![welcome screen](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/welcome_screen.jpg?raw=true)
4. Click Start under the free trial section, and follow the prompts as needed to give them your personal information
### IoT Hub setup
5. Once you finish entering the personal information, you will be taken to the "quickstart center." Search for "IoT Hub" and click on it.
![search for iot hub](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/search_for_iot_hub.jpg)
6. On the IoT Hub page, click the "Add" button
![IoT Hub](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/iot_hub_landing.jpg?raw=true)
7. Move through the prompts, giving your IoT Hub a name and setting some configurations. Starting out, you probably want to select "F1: Free tier" in the "Size and Scale" section (shown here).
![size and scale](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/size_and_scale.jpg?raw=true)
8. Finishing moving through the prompts, then click "Create." You will see a screen like this, saying that your deployment is underway.
![deployment underway](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/deployment_underway.jpg?raw=true)
9. Wait until the deployment is complete, which shouldn't take more than a couple of minutes. Click on "Go to resource"
![deployment complete](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/deployment_complete.jpg?raw=true)
10. You will be taken to the IoT Hub you just created!
### IoT Edge setup
11. On the left hand side of the IoT Hub page, scroll down and click on IoT Edge.
12. Once on the IoT Edge screen, click on "Add an IoT Edge device"
![IoT Edge](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/iot_edge_landing.jpg?raw=true)
13. Choose a device id, then click save. You will then see more information about the device you created. In particular, note that you can view the primary and secondary "Connection Strings." We will use one of these later on
![IoT Edge device](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/iot_edge_details.jpg?raw=true)
### Terminal setup
14. Click on the terminal icon on the top of the page (just to the right of the search bar). This should open up a terminal in the bottom part of the screen.
15. You will see a message that you need to create storage in order to use this terminal. Click on this, but note that **there will be a monthly fee associated with this storage.** You will likely have promotional credit, and it probably doesn't cost very much anyway, but keep this in mind!
![create storage](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/create_storage.jpg?raw=true)
16. Run the following command in the terminal to set up the event monitoring service we will use later. `az extension add --name azure-iot`
17. The cloud setup is complete!

## Set up Azure IoT Edge Runtime on the device
In order to send any data from your device to the cloud, you need to have Azure IoT Edge runtime installed.

### Install on Ubuntu (optional, for testing)
For initial testing, you may want to first try sending messages from your development machine to get a feel for Azure and to verify that your IoT Hub is set up correctly. Microsoft has a great [help document](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-install-iot-edge-linux) which explains how to install this on Linux, but I will also share the relevant portions here. They also have a [similar document](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-install-iot-edge-windows) for Windows, but I did not test this at all. Here, I will assume the development machine is Ubuntu 18.04.

Run the following commands to install Azure IoT Edge on Ubuntu:
```
curl https://packages.microsoft.com/config/ubuntu/18.04/multiarch/prod.list > ./microsoft-prod.list
sudo cp ./microsoft-prod.list /etc/apt/sources.list.d/
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo cp ./microsoft.gpg /etc/apt/trusted.gpg.d/
sudo apt-get update
sudo apt-get install moby-engine
sudo apt-get install moby-cli
sudo apt-get update
sudo apt-get install iotedge
```
To verify the installation, see the [verify installation](#Verify-installation-of-IoT-Edge) section below.

### Install on target device
To install IoT Edge on your target device, there is a very convenient and easy to use Yocto layer called [meta-iotedge](https://github.com/Azure/meta-iotedge) available from azure on GitHub. At the time of this writing, this layer depends on a three other layers: [meta-rust](https://github.com/meta-rust/meta-rust), [meta-virtualization](http://git.yoctoproject.org/cgit/cgit.cgi/meta-virtualization), and [openembedded-core](https://github.com/openembedded/openembedded-core), but check the README on [meta-iotedge](https://github.com/Azure/meta-iotedge) for the most up-to-date dependencies and requirements. I did not have many issues installing these layers. After cloning the repositories into your build directory, a simple `bitbake-layers add-layer <layer-name>` for each layer worked just fine.

To verify the installation, see the [verify installation](#Verify-installation-of-IoT-Edge) section below.

### Verify installation of IoT Edge
To check if IoT Edge runtime installed correctly, you can use some or all of the following commands:
1. `systemctl status iotedge` - This should give you the status of the IoT Edge Daemon. It should be running.
2. `sudo iotedge check` - This runs some automated checks. You will likely get some errors, but as long as it starts running, that is enough validation for now.
3. `journalctl -u iotedge --no-pager --no-full` will show you the daemon logs
4. `sudo iotedge list` will list the running modules. You should see at least one module (called edgeAgent)

## Build Azure IoT SDK

## Send data from the device to the cloud

### Sample application

### Custom application