# Camera Setup
### Prerequisites
*attribute to [spinnaker_sdk_camera_driver](https://github.com/neufieldrobotics/spinnaker_sdk_camera_driver)*

The pre-requisites for this repo include:
* ros-kinetic-desktop-full
* Download and install [spinnaker SDK](https://flir.app.boxcn.net/v/SpinnakerSDK/folder/74727114471)
* ros-kinetic-cv-bridge
* ros-kinetic-image-transport
* libunwind-dev

```bash
# after installing spinnaker verify that you can run your cameras with SpinView

# after installing ros, install other pre-requisites with: 

$ sudo apt install libunwind-dev ros-kinetic-cv-bridge ros-kinetic-image-transport

# After Downloading spinnaker SDK
$ cd <path/to/download>; tar xvzf <file>.tar.gz; cd <extracted/path>
$ ./install_spinnaker.sh
```

### Running
Follow the Autoware_spinnaker runtime_manager or [launch method](https://github.com/autowarefoundation/autoware/tree/master/ros/src/sensing/drivers/camera/packages/pointgrey#spinnaker).
### Other reference
[Sensor Manual1](https://flir.app.boxcn.net/s/4nmu4yffg9h7qov46w5ijcude99nks0u/file/418603801042)\
[Sensor Manual2](http://www.ux.uis.no/~karlsk/ELE610/BFLY-U3_GettingStarted.pdf)\
[SpinView App](https://flir.app.boxcn.net/s/4nmu4yffg9h7qov46w5ijcude99nks0u/file/418589003904)\
[USB3.0 Setting](https://www.flir.asia/globalassets/support/iis/application-notes/tan2012007-using-linux-usb3.pdf)



# Camera Hardware
## Sensor -- [Blackfly S BFS-U3-13Y3C](https://www.ptgrey.com/products/blackfly-s-usb3/?model=BFS-U3-13Y3C-C)
### MODEL: 1.3 MP, 1280 X 1024, COLOR, 170 FPS, ON SEMI PYTHON 1300
**OVERVIEWS**

|   Spec1    |    Value    |             |             |    Spec2     |    Value     |
|   :----:   |    :---:    |    :---:    |    :---:    |    :---:     |    :---:     |
| Frame Rate |   170 FPS   |             |             | Sensor Type  |     CMOS     |
| Resolution | 1280 × 1024 |             |             |Sensor Format |     1/2"     |
| Pixel Size |    4.8 µm   |             |             |  Megapixels  |    1.3 MP    |
|   Chroma   |    color    |             |             |  Pixel Size  |    4.8 µm    |
|    ADC     |    10-bit   |             |             |  Lens Mount  |   C-mount    |
|            |             |             |             |Readout Method|Global shutter|

**ENVIRONMENTAL**

|         Environment        |              Value               |
|   :-------------------:    |              :---:               |
|     Operating Humidity     |    20 to 80% (no condensation)   |
|    Operating Temperature   |            0° to 50°C            |
|       Storage Humidity	 |    30 to 95% (no condensation)   |
|     Storage Temperature    |           -30° to 60°C           |

**FEATURES**

 ITEM | VALUE
 :--: | :---:               
 Image Processing  |  Color correction matrix, gamma, lookup table, saturation, and sharpness
 Acquisition Modes  |  Continuous, Single Frame, Multi Frame
 Flash Memory  |  6 MB non-volatile memory
 Image Buffer  |  240 MB
 User Sets  |  2 user configuration sets for custom camera settings
 Partial Image Modes  |  Pixel binning, decimation, ROI

**PERFORMANCE**

 ITEM | VALUE
 :--: | :---:           
 Absolute Sensitivity Threshold (y)  |  25.97
 Temporal Dark Noise (e-)  |  9.45
 Dynamic Range dB  |  55.33

**PHYSICAL**

 ITEM | VALUE
 :--: | :---:   
 Auxiliary Output  |  3.3 V, 120 mA maximum
 Interface  |  USB 3.1 Gen 1
 Non-isolated I/O Ports  |  1 bi-directional, 1 input
 Opto-isolated I/O Ports  |  1 input, 1 output
 Dimensions [W x H x L]  |  29 mm × 29 mm × 30 mm

**POWER**

 ITEM | VALUE
 :--: | :---:
 Power Consumption  |  <3 W
Power Requirements  |  8-24 V via GPIO or 5 V via USB3

**RECOMMENDED SYSTEM CONFIGURATION**

 ITEM | VALUE
 :--: | :---:
 Hard Drive  |  200 MB hard drive space
 RAM  |  2 GB RAM or more
 Port  |  USB 3 Port
 Operating System  |  Windows or Linux (32–bit or 64–bit)
 CPU  |  3.1 GHz or equivalent CPU

 ## Lens -- [FUJINON DF6HA-1B](https://www.rmaelectronics.com/fujinon-df6ha-1b-1-2-6mm-f1-2-manual-iris-c-mount-lens-1-5-megapixel-rated/)


**TECHNICAL Specification**

 ITEM | VALUE
 :--: | :---:
Format  |  1/2"
Mount  |  C-Mount
Focal length  |  6 mm
Focus  |  Manual
Iris Range  |  F1.2 - F16
Iris  |  Manual
Back Focal Distance (In Air)  |  11.44 mm
Exit Pupil Position (From Image Plane)  |  -46 mm
Object Dimensions at M.O.D.  |  122 × 92 mm
Angular Field of View  |  56°09′ × 43°36′
Focusing Range (From Front of the Lens)  |  ∞ - 0.1 m
Filter Thread  |  M27 × 0.5 mm
Mass  |  55 g