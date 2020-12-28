## Project Description

This project is made to Interface `Intel Openvino` a computer vision tool with `Security Barriers` to make them  Smart. It essentially provides computer vision which helps to *Auto-mate* the working of the `Security Barriers` instead of manual controlling and helps to keep a log of *Vehicles* going in and out.

# Hardware Assembly
- [**Raspberry Pi 4 model b**](#microcontroller)
- [**Relay Module**](#relay)

## Microcontroller 

![Raspi3](https://robu.in/wp-content/uploads/2019/06/Raspberry-Pi-4-2GB-RAM.jpg)

Microcontroller such as `Raspberry pi ` and above can be used in this project as its processing is enough for Computer vision at the same time can be used to interface with `Hardware` easily. We need 3 pins as output from the Microcontroller to the `Relay`. In this case, we use [**Raspi 4 B**](https://www.aliexpress.com/item/4001116237432.html?spm=a2g0o.productlist.0.0.5c676bdaqf4aVR&algo_pvid=560e4b4c-4005-4490-895c-19aba9b55a9e&algo_expid=560e4b4c-4005-4490-895c-19aba9b55a9e-0&btsid=0b0a555b16061420936697535e0790&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_)

### Description on Raspberry Pi 4 Model B

1. 2GB/4GB/8GB RAM with 16GB/32GB SD card.
1. Provides 1 ABS case, there are 2 colours, black and transparent, that you can choose. The ABS case can install a cooling fan, which will provide good heat dissipation for your Pi 4B.
1. 5V 3A Type C power adapter with on/off switch button, convenient to control the power.
1. 4pcs heat sink with cooling fan, provide good heat dissipation for your Pi 4B.
1. 1.5m Micro HDMI to HDMI, use to connect the Raspberry Pi to LCD.
1. SD card reader, a device for reading SD memory card

**The Package Contains** : 1 x Raspberry Pi 4 Model B (2GB RAM) 1 x ABS Case 1 x Switch Power Adapter (EU/US/UK/AU) 1 x 4pcs Heat sink 1 x 16GB SD Card 1 x SD Card Reader 1 x Cooling Fan 1 x 1.5M Micro HDMI Cable

![RAsp](https://ae01.alicdn.com/kf/Hf805b9b141fe479b9b0ba0bad30bcbf3S.jpg) 




## Relay 

![Relay](https://ae01.alicdn.com/kf/HTB1xCULFrGYBuNjy0Foq6AiBFXao/3-3V-5V-3-Channel-Relay-Module-5mA-With-Optocoupler-Isolation-Compatible-Signal.jpg_Q90.jpg_.webp)

We use [**3 channel relay**](https://www.aliexpress.com/item/32815914632.html) because we need 3 signals ie. `Open`, `Close` and `Stop`.

## Description

1. Size:63*42*20mm
1. Power Supply Voltage:5V
1. Trigger Level:3V-7V trigger
1. Trigger Current:5mA
1. Control Voltage:AC 0-250V or DC 0-30V
1. Control Current:0-7A
1. Function: weak current control strong current (low voltage control high voltage; level signal control mechanical signal)



_**Note**_: Full Hardware working of the project can be found [Here](https://gitlab.iotiot.in/shunya/products-on-shunya/smart-security-barrier/issues/7). 


**IMPORTANT**: Connect I/O pins **7**,**8** and **9** of `Raspi` to `CH1`, `CH2`, and `CH3` of 3 channel relay module




# Software Requirements
To Run the Openvino  on your Ubuntu 16.04 laptop or Raspi there are 5 steps
- Install Intel Openvino toolkit on your laptop.
- Compile and build the demo.
- Download the models for the demo.
- Download the Video file to be processed for the demo.
- Run the demo.


## Installation

- [**Installing Intel Openvino**](#installing-intel-openvino)
- [**Building The project**](#building-the-project)
- [**Downloading Models**](#downloading-models)

### Installing Intel Openvino

- Download the openvino toolkit from [Here](https://software.intel.com/content/www/us/en/develop/tools/openvino-toolkit.html) and choose the following version `Version 2020.3 Long-Term Support (LTS) Release` in order to ensure proper working without any errors as this version is tested completely.

![Openvino](https://gitlab.iotiot.in/shunya/products-on-shunya/intel-openvino-demos/uploads/88f88f6deb9022eb98bbe6dbdb4a4437/Selection_172.png)

- Untar `l_openvino_toolkit_p_2020.3.194_online.tgz`
- Run `./install_GUI.sh`
- It asks you to run `sudo -E install_openvino_dependencies.sh` to install the dependencies
- I have it installed in the `/home/xavierallem/opt/intel` folder(The folder will change According to the folder created in your laptop/PC).
- Keep clicking on the next button till the Installation is complete.

### Building the Project
__*Note*__:- the folder will change according to your laptop/PC
- Setup openvino env, by running command `source /home/xavierallem/opt/intel/openvino/bin/setupvars.sh`.
- Clone `Intel Openvino` Repository from [Here](https://gitlab.iotiot.in/shunya/products-on-shunya/intel-openvino-demos/tree/Alpha)
- Unzip and Copy `security_barrier_camera_demo_with_videos` folder
- Go to `/home/xavierallem/opt/intel/openvino/inference_engine/demos` and paste/replace the copied folder
- Run `./build_demos.sh`

This will compile and build the `Security Barrier` project 


### Downloading Models

I have added a `models` folder in the `security_barrier_camera_demo_with_videos` folder itself. In case if you want to download the models follow the steps below: -

- Download the models and their XML file from [Here](https://download.01.org/opencv/2020/openvinotoolkit/2020.3/open_model_zoo/models_bin/1/)


For  this project, we need 3 models, which are 

1. *vehicle-license-plate-detection-barrier-0106*
1. *vehicle-attributes-recognition-barrier-0039*
1. *license-plate-recognition-barrier-0001*

I have used the smallest versions which are`INT16-INT8` version of the models. After downloading create a folder named `models` in `security_barrier_camera_demo_with_videos` folder itself and save these file there.

**_Note_**:- The ` license-plate-recognition-barrier` model used in this project is trained using Chinese number plates hence we need Indian trained number plate model.

## Project Run

To run the project after installing and building the project

- Go to `/home/xavierallem/opt/intel/openvino/inference_engine/demos`
- Open Terminal in this folder and run 
```bash
./startSmartCamera.sh
```
And that is how we run this project

## Working

The code scans for `License Plate` number through `Computer Vision` using a Camera and gets the `License Plate` and sends it to a `Check()` function which checks that if the `License Plate` is Whitelisted and saved in `test.json` *JSON* file. If the `License Plate` is found in the `test.json` file then it will trigger the relay function to Actuate `Security Barrier`. The relay function when activated named `Relay_Interface` will send `OPEN` signal with boolean `True` value to actuate the Relay which in turn actuates the `Security Barrier` to Open or vice-versa.
A detailed explanation can be found [Here](https://gitlab.iotiot.in/shunya/products-on-shunya/smart-security-barrier/issues/7).


__*Note*__:- Since I have coded the commands in the shell, ensure to properly follow the instructions else if folders aren't matched then the project won't run










