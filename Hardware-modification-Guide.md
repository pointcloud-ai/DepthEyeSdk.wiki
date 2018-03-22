# Caution
* If you need to change the hardware, please do it after a full understanding of the risk.

* If the hardware is changed，calibration must need to be processed. 

### 1.Outline
DepthEyes-H1 is a TOF 3D camera module based on TI OPT8320 chip. It can get real-time depth image streaming by our SDK provided in this github.  
The performance of this camera module may be not satisfied the requirement of some customers, we offer this document for instructions of ''how-to'' making modification on this module in hardware level.
### 2.Hardware explanation
As for customers, the light source board is the only replacement part of module. Detail schematic drawing of the circuit board can be seen at this [PDF](https://github.com/pointcloud-ai/DepthEyeSdk).  
[图片1,模组外观]  
If needed, you can disassemble the Illum-v1.2 light source board, and make some modification on it.  
[图片2,光源板]
### 2.Instructions of modifications
Customer may replace the circuit elements described in [Picture2]. Each of them is designed for the following reasons:   
##### U1: Current limiting switch
It is required that this element is chosen according to the specification of LEDs. The factory-packed type of LED is SFH4713A from OSRAM, and its peak current is 1A. Therefore, the TPS2065 from TI is selected as U1 for current limiting switch. This hardware we provided is tuned to meet 2 meters range of detection, it is optional to replace U1 with smaller current limitation switch if you need closer range. And this could reduce power consumption and heat generated.Some optional IC can be found in [Appendix 1].  
