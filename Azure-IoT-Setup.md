# How to set up Azure IoT
## Overview
This article explains how to set up Azure IoT - both on the device side and the cloud side. The following topics will be discussed:
1. [**Set up Azure IoT Hub**](#Set-up-Azure-IoT-Hub)
    1. [Account setup](#Account-setup)
    2. [IoT Hub setup](#IoT-Hub-setup)
    3. [IoT Edge setup](#IoT-Edge-setup)
    4. [Terminal setup](#Terminal-setup)
2. [**Set up Azure IoT Edge Runtime on the device**](#Set-up-Azure-IoT-Edge-Runtime-on-the-device)
    1. [Install on Ubuntu (optional, for testing)](#Install-on-Ubuntu-(optional,-for-testing))
    2. [Install on target device](#Install-on-target-device)
    3. [Verify installation of IoT Edge](#Verify-installation-of-IoT-Edge)
3. [**Build Azure IoT SDK**](#Build-Azure-IoT-SDK)
    1. [Build Azure IoT SDK on Ubuntu](#Build-Azure-IoT-SDK-on-Ubuntu)
    2. [Build Azure IoT SDK in Yocto](#Build-Azure-IoT-SDK-in-Yocto)
4. [**Send data from the device to the cloud**](#Send-data-from-the-device-to-the-cloud)
    1. [Sample application](#Sample-application)
    2. [Custom application](#Custom-application)
    3. [Receiving messages in the cloud](#Receiving-messages-in-the-cloud)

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

Run the following commands to install Azure IoT Edge on Ubuntu 18.04:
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
To install IoT Edge on your target device, there is a very convenient and easy to use Yocto layer called [meta-iotedge](https://github.com/Azure/meta-iotedge) available from Microsoft on GitHub. At the time of this writing, this layer depends on a three other layers: [meta-rust](https://github.com/meta-rust/meta-rust), [meta-virtualization](http://git.yoctoproject.org/cgit/cgit.cgi/meta-virtualization), and [openembedded-core](https://github.com/openembedded/openembedded-core), but check the README on [meta-iotedge](https://github.com/Azure/meta-iotedge) for the most up-to-date dependencies and requirements. I did not have many issues installing these layers. After cloning the repositories into your build directory, a simple `bitbake-layers add-layer <layer-name>` for each layer worked just fine.

To verify the installation, see the [verify installation](#Verify-installation-of-IoT-Edge) section below.

### Verify installation of IoT Edge
To check if IoT Edge runtime installed correctly, you can use some or all of the following commands:
1. `systemctl status iotedge` - This should give you the status of the IoT Edge Daemon. It should be running.
2. `sudo iotedge check` - This runs some automated checks. You will likely get some errors, but as long as it at least starts running, you can be confident that IoT Edge has been installed correctly.
3. `journalctl -u iotedge --no-pager --no-full` will show you the daemon logs
4. `sudo iotedge list` will list the running modules. You should see at least one module (called edgeAgent)

## Build Azure IoT SDK
In order to create a custom Azure application, or even to try one of Azure's own examples, you need to build and install the [Azure IoT C SDK](https://github.com/Azure/azure-iot-sdk-c) on your machine. This section provides instructions on how to do that for both Ubuntu (for development/testing purposes) as well as using Yocto.

Alternatively, you could try using their [Python SDK](https://github.com/Azure/azure-iot-sdk-python), but I have no experience with this and this will not be covered here.

### Build Azure IoT SDK on Ubuntu
Installing the Azure IoT C SDK on Ubuntu is very easy, thanks to the `azure-iot-sdk-c-dev` package, provided by Microsoft, which can be installed using `apt-get`. See [this document](https://github.com/Azure/azure-iot-sdk-c/blob/master/doc/ubuntu_apt-get_sample_setup.md) for the most up-to-date details, but you can run the following commands to install the SDK on Ubuntu:
```
sudo apt-get install cmake build-essential
sudo apt-get install -y software-properties-common
sudo add-apt-repository ppa:aziotsdklinux/ppa-azureiot
sudo apt-get update
sudo apt-get install -y azure-iot-sdk-c-dev
```
And that's it! You should be ready to run Azure's example programs or start creating your own!

### Build Azure IoT SDK in Yocto
Building the Azure IoT SDK in Yocto proved to be the most difficult step in setting up Azure. This section is complicated and has a lot of details, so please read it carefully.

#### Background and problems I faced
Start by looking at [meta-iot-cloud](https://github.com/intel-iot-devkit/meta-iot-cloud). This layer provides recipes for building the [Azure IoT C SDK](https://github.com/Azure/azure-iot-sdk-c), along with other libraries that this SDK depends on (such as [azure-c-shared-utility](https://github.com/Azure/azure-c-shared-utility), [azure-macro-utils-c](https://github.com/Azure/azure-macro-utils-c), [azure-uhttp-c](https://github.com/Azure/azure-uhttp-c), [azure-uamqp-c](https://github.com/Azure/azure-uamqp-c), [azure-umqtt-c](https://github.com/Azure/azure-umqtt-c), and others).

I had quite a bit of trouble getting these recipes to build all of the libraries required by my custom application - see [this issue](https://github.com/intel-iot-devkit/meta-iot-cloud/issues/70) on GitHub for the problems I had. Eventually I resolved the issues, and even opened two pull requests ([#71](https://github.com/intel-iot-devkit/meta-iot-cloud/pull/71) and [#72](https://github.com/intel-iot-devkit/meta-iot-cloud/pull/72)) with fixes for these issues. Unfortunately, my pull requests did not get merged, but the maintainer of meta-iot-cloud followed up with two very similar commits ([here](https://github.com/intel-iot-devkit/meta-iot-cloud/commit/03341a8f856c57167d820ebd935c084fac97540a) and [here](https://github.com/intel-iot-devkit/meta-iot-cloud/commit/50f3c578a398ef0473f328a56f121d8c31356abc)) on the master branch that provide the same fixes. With these changes in place, you (hopefully) shouldn't have many issues getting the SDK to build the libraries you need for your application.

#### Enabling features with `PACKAGECONFIG`
To build some of the extra libraries your application may need, you will probably need to use some of the `PACKAGECONFIG` options available for the `azure-iot-sdk-c` recipe. You can learn about `PACKAGECONFIG` [here](https://www.yoctoproject.org/docs/2.4.2/ref-manual/ref-manual.html#var-PACKAGECONFIG), but basically it allows you to enable or disable particular features of a recipe. **This was one of the key elements of the pull requests I mentioned above - in order to interface with the IoT Edge runtime on the device, we need to the SDK to build with the** `use_edge_modules` **flag set, meaning we need to enable the** `edge` **feature in the** `PACKAGECONFIG` **of this recipe.**

Thankfully, this is easy to do. In your `local.conf` file, you can append to the `PACKAGECONFIG` of a particular recipe. You will need to add at least `edge` to the `azure-iot-sdk-c` recipe, but you will likely need a few more features as well, depending on your application. As an example, I put the following line in my `local.conf` file to enable the `ampq`, `mqtt`, `http`, and `edge` features while building the `azure-iot-sdk-c` recipe.
```
PACKAGECONFIG_pn-azure-iot-sdk-c_append = "amqp mqtt http edge"
```
If you have a build script, you could even automate this step by adding a line in your build script similar to this one:
```
echo "PACKAGECONFIG_pn-azure-iot-sdk-c_append = \"amqp mqtt http edge\"" >> ./conf/local.conf
```

As an alternative to placing this line in your `local.conf` file, you could also modify your layer directly by putting this line into the `layer.conf` or in a `.bbappend` file, but I thought it was cleaner to leave the layer as is and only modify the `conf/local.conf` file.

#### Solution
Assuming the fixes mentioned above work and you set up `PACKAGECONFIG` to build the extra features you need, the rest should (hopefully) go pretty smoothly. You just have to add the [meta-iot-cloud](https://github.com/intel-iot-devkit/meta-iot-cloud) in your build repository, then run `bitbake-layers add-layer meta-iot-cloud`.

Note, however, that **some of the older branches of meta-iot-cloud use an outdated version of the SDK.** Using the thud branch, for example, the SDK version it builds is from 2018, which doesn't even include building the edge modules! So if you are trying to use an older version of Yocto and still get this SDK built correctly, look at [these layers](https://github.com/cu-ecen-5013/yocto-stm32mp1/tree/azure-iot/layers/meta-st/meta-aesd/recipes-azure) I have added. Essentially, I just copied the recipes from master of meta-iot-cloud and made sure they built with the thud branch.

#### Debugging build issues
If, despite the process and fixes mentioned here, you run into issues building the SDK or have errors regarding missing libraries, here are some things that helped me figure out what was going on.
1. **Dig into the** `CMakeLists.txt` **file** in the root directory of [azure-iot-sdk-c](https://github.com/Azure/azure-iot-sdk-c). To start debugging missing libraries or other errors, it will really help to have a solid understanding of the build process they use. Learn what, how, and when particular components/features/dependencies of the SDK are built. You may find, for example, that you need to set a particular flag during the build in order to build a certain library.
2. **Ask questions** to people who have experience with this SDK. The maintainer of [meta-iot-cloud](https://github.com/intel-iot-devkit/meta-iot-cloud), for example, was very helpful and responsive - you could open a GitHub issue and ask for help or advice. You could also try opening an issue on [azure-iot-sdk-c](https://github.com/Azure/azure-iot-sdk-c), but I can't speak as to how helpful or responsive they will be. Dan, Atharva, and I have also gained a lot of experience with this SDK in working through all these issues this semester.
3. **Start with one issue at a time.** If you're missing a few libraries, for example, pick one and figure out how you can build it. Maybe it can be built as part of the SDK by enabling the right build flag, or maybe you need to build it yourself and create a new recipe (as I did for [building the azure-uhttp-c library](https://github.com/intel-iot-devkit/meta-iot-cloud/pull/71)). Once that library or issue is resolved, move on to the next one.

## Send data from the device to the cloud
This section describes how to build an application that sends data from your device to the cloud

### Sample application
You may want to start by running an existing example (on your development machine) to get familiar with how to use the SDK. I used the [iothub_convenience_sample](https://github.com/Azure/azure-iot-sdk-c/tree/master/iothub_client/samples/iothub_convenience_sample), which is a great example to start out with because it just sends some made up temperature and humidity sensor readings to the cloud every few seconds. Follow these instructions to build and run this sample:
1. Clone and initialize the repository (if you haven't already)
```
git clone https://github.com/Azure/azure-iot-sdk-c.git
cd azure-iot-sdk-c
git submodule update --init
```
2. Make sure pkg-config is installed
```
sudo apt-get install pkg-config
```
3. Run cmake
```cd azure-iot-sdk-c
mkdir cmake
cd cmake
cmake ..
```
4. Build and run the example
```
cd iothub_client/samples/iothub_convenience_sample/
make
./iothub_convenience_sample
```
The example should send data to the cloud every few seconds! To receive the messages in the cloud, see [Receiving messages in the cloud](#Receiving-messages-in-the-cloud).

### Custom application
To build your own custom application, I would recommend following the example above as a model for how to send data to the cloud. You could reuse a lot of code from this example to create your own application that sends messages to the cloud. To build your application, the easiest way is by using cmake. You can refer to [this example](https://github.com/cu-ecen-5013/yocto-stm32mp1/tree/azure-iot/azure-sample-application) for a simple application that sends a message to the cloud and is built using cmake.

For reference, the output of this application will look similar to this screenshot. Note that the status reported is `IOTHUB_CLIENT_CONFIRMATION_OK` - this is what you should look for to verify that the message(s) were sent successfully.
![app output](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/app_output.jpg?raw=true)

To build this application in Yocto, it is very important that you get `DEPENDS` and `RDEPENDS` set correctly (you can also learn more about what these do here: [DEPENDS](https://www.yoctoproject.org/docs/2.4.2/ref-manual/ref-manual.html#var-DEPENDS), [RDEPENDS](https://www.yoctoproject.org/docs/2.4.2/ref-manual/ref-manual.html#var-RDEPENDS)). The application will have a build-time dependency on `azure-iot-sdk-c`, and it will have a run-time dependency on `iotedge-cli` and `iotedge-daemon`. Other than this, the recipe is very simple and straightforward! Refer to [this recipe](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/layers/meta-st/meta-aesd/recipes-azure-app/azure-app/azure-app_git.bb) as an example. Note that this recipe uses cmake to build the application.

### Receiving messages in the cloud
To receive messages in the cloud, follow these instructions:
1. Go to your [azure portal](https://portal.azure.com), and click on the terminal icon to the right of the search bar.
2. If you have not done so already, follow the instructions in the [Terminal setup](#Terminal-setup) section to get your terminal set up correctly.
3. Run the following command to start monitoring events, where `<my-hub-name>` is the name of the IoT Hub you created earlier
```
az iot hub monitor-events --hub-name <my-hub-name> --output table
```
4. If it's not running already, run a sample application or your own application that sends messages to the cloud. The messages will show up in your terminal like this:
![portal monitor](https://github.com/cu-ecen-5013/yocto-stm32mp1/blob/azure-iot/screenshots/azure_portal_monitor.jpg?raw=true)

This is the simplest way to view incoming events, but it requires you to have the terminal open to view the events. There are also a lot of other things you can do with incoming events, such as storing them to view later, but unfortunately I did not have enough time this semester to experiment with these other features. Take some time to explore your IoT Hub, as well as the other services Azure offers, such as Event Hubs, Event Grid Subscriptions, and more!