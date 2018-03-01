# DepthEyeSdk

Please send mail to sdk@pointcloud.ai for any issue. We will reply you asap.



## Viewer 
<font color=#00ffff>内容</font>
* [Windows Voxel Viewer]( http://statics3.seeedstudio.com/assets/file/bazaar/product/Windows_Viewer.rar) 【[<font color=red>Must do action</font> : Window version Voxel Viewer config setting]( 
https://github.com/pointcloud-ai/DepthEyeSdk/wiki/Window-version-Voxel-Viewer-config-setting)】

* [Viewer Quick Start Guide]( http://www.ti.com.cn/cn/lit/ug/sbou157/sbou157.pdf)

![Voxel Viewer Snapshot](https://raw.githubusercontent.com/pointcloud-ai/DepthEyeSdk/master/third_party/images/VoxelViewerSnapshot.jp2)


## Getting started

### 1) SET VOXEL_SDK_PATH

To install vim and cmake, please run:

`sudo apt-get install cmake vim `

Please run `# uname -a` to check system platform version first.

|Plateform | SDK Path |
|- | :-: | 
|Ubuntu 14.04 |/third_party/voxelsdk_ubuntu_3.13|
|Ubuntu 16.04 | /third_party/voxelsdk_ubuntu_4.13|
|MacOs | /third_party/voxelsdk_osx|


Modify .bashrc to set environment variables：

`# vim ~/.bashrc`

add below source code to the end of bashrc file：
```
export VOXEL_SDK_PATH="your_directory/third_party/voxelsdk_ubuntu_3.13"
export PATH=$VOXEL_SDK_PATH/lib:$VOXEL_SDK_PATH/bin:$PATH
```

PS：Please remember to replace voxelsdk_ubuntu_3.13 with your system platform.

We need to make above changes come into effect：
 
`# source ~/.bashrc`

Finally, echo the constant to verify ：

`# echo $VOXEL_SDK_PATH`

### 2) SET USB Driver
(For Ubuntu only)
```
sudo cp ./third_party/udev/rules.d/72-DepthEyeH1CDK.rules /etc/udev/rules.d/

sudo chmod a+x /etc/udev/rules.d/72-DepthEyeH1CDK.rules

sudo udevadm control --reload
```

### 3) Make

In the root directory of SDK, run below commands one by one：

```
$ mkdir build

$ cd build/ 

$ cmake ..

$ make 
```

You can get message as below : 

`[100%] Built target H1AsciiSample`

Plug the module and run it:

`./bin/H1AsciiSample`

You can see the result!

![H1AsciiSample's result](https://raw.githubusercontent.com/pointcloud-ai/DepthEyeSdk/master/third_party/images/ascii_depth_data.jpeg)


## Reference
* [Comparison of depth information obtaining solution](https://github.com/pointcloud-ai/DepthEyeSdk/wiki/Comparison-of-depth-information-obtaining-solution)

## Advance
PS: You may need to register account on TI.com to view below articles:
* [3D Time of Flight system offset calibration](https://training.ti.com/3d-time-flight-system-offset-calibration?)

* [3D time-of-flight image filtering](https://training.ti.com/3d-time-flight-image-filtering)

* [Application deep dive: Gesture control](https://training.ti.com/session-18-application-deep-dive-gesture-control)


## Modify Hardware  


You can modify some of the hardware according to the information we provide to meet your needs

[Hardware modification Guide](https://github.com/pointcloud-ai/DepthEyeSdk/wiki/Hardware-modification-Guide).


## Common problem

### Lack of power supply

Need to add usb hub. Then insert the double head USB cable together on the USB hub.