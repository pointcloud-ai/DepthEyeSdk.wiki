# Caution
* If you need to change the hardware, please do it after a full understanding of the risk.

* If the hardware is changed，calibration must need to be processed. 

### 1.Outline
DepthEyes-H1 is a TOF 3D camera module based on TI OPT8320 chip. It can get real-time depth image streaming by our SDK provided in this github.  
The performance of this camera module may be not satisfied the requirement of some customers, we offer this document for instructions of ''how-to'' making modification on this module in hardware level.
### 2.Hardware explanation
As for customers, the light source board is the only replacement part of module. Detail schematic drawing of the circuit board can be seen at this [PDF](https://github.com/pointcloud-ai/DepthEyeSdk/blob/master/wiki_image/deptheyes-h1-led-sch.pdf).  
![ModuleOverview](https://github.com/pointcloud-ai/DepthEyeSdk/blob/master/wiki_image/ModuleOverview.png)   
If needed, you can disassemble the Illum-v1.2 light source board, and make some modification on it.  
![ModuleLightSource](https://github.com/pointcloud-ai/DepthEyeSdk/blob/master/wiki_image/ModuleLightSource.png)
### 3.Instructions of modifications
Customer may replace the circuit elements described in [Picture2]. Each of them is designed for the following reasons:   
##### U1: Current limiting switch
It is required that this element is chosen according to the specification of LEDs. The factory-packed type of LED is SFH4713A from OSRAM, and its peak current is 1A. Therefore, the TPS2065 from TI is selected as U1 for current limiting switch. This hardware we provided is tuned to meet 2 meters range of detection, it is optional to replace U1 with smaller current limitation switch if you need closer range. And this could reduce power consumption and heat generated.Some optional IC can be found in [Appendix 1].
##### LED: Active light source of Module
This type of LED generates 850nm Infrared light, it is capable of capturing image in 2 meters range with combination of TPS2065 current limiting switch. It is also optional to replace more powerful LEDs to meet larger range of detection, and the U1 may change at the same time.
##### R1: Reserved.
Some of the current limiting switch is adjustable, and it is tuned by extra resistance to reach satisfied current. For example, SY6280, which is tuned by extra resistance to adjust the value of current.  
### 4.Attention
*  If you are happy with closer range of object detection, you only need to replace the U1 with smaller current limitation IC, such as TPS2041C which the current limit is 0.5A. Therefore, the camera module can be driven by USB2.0 from most computers on market. The range of detection is approximately 50 cm at this configuration.
*  It is also possible to get larger range of detection on condition that U1, LED1 and LED2 is replaced. Note that changing more powerful light source could lead to stability issues of power supply, customer need to take care of this scenario.
* |       |       |
  |:------|:------|
  | FOV-D | 90°   |
  | FOV-H | 75°   |
  | FOV-V | 60°   |  
The specification of camera lens is listed above. 
please note that whether the angle of lens is matched.
*  After modification of hardware, the distance of detection in depth image could be incorrect. The main reason may be the calibration parameters are not suitable for new hardware settings, please contact us if you have above issues.
### 5.Appendix
##### Appendix 1
![OptionalIC](https://github.com/pointcloud-ai/DepthEyeSdk/blob/master/wiki_image/%20OptionalCurrentIC.png)
