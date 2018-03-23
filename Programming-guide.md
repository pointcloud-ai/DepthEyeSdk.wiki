## Getting start
This guide is writing based on H1AsciiSample.cpp in this repository.
#### Setting Log level:(Required)
``` C++
Voxel::logger.setDefaultLogLevel(LOG_ERROR);
```
There are four log level can be chosen:  
``` C++
LOG_CRITICAL,  
LOG_ERROR,  
LOG_WARNING,  
LOG_INFO,  
LOG_DEBUG
```
#### Connect Depth Camera:(Required)
``` C++
depthEyeSys.connect();
```
#### Filters and range setting:(Optional)
``` C++
//HDR filter
depthEyeSys.enableFilterHDR();
//Flying pixel filter
depthEyeSys.enableFilterFlyingPixel(500);
//Attention: only one of the following configuration set can be open
// for 10fps long range option
depthEyeSys.setMode(PointCloud::PRICISTION);
// for 30fps  shor range option
depthEyeSys.setMode(PointCloud::STANDARD);
```
* Illustrations about FlyingPixel filter  
The main target is to reduce the unstable pixel at the depth frame. The parameters in this function ranges from 0 to 10000.  
It applies an morphological operations masks on image, and reduce the unstable pixels around the edges of objects.
#### Register data callback:(Required)
The following function require a callback instance which you might write your own callback code.
``` C++
//for raw data, that is, phase, amplitude, flags and ambient
depthEyeSys.registerRawDataCallback(rawdataCallback);
//for point cloud data
depthEyeSys.registerPointCloudCallback(pointcloudCallback);
```
Following are examples of two type of callbacks, one is the raw data callback, the other is point-cloud data callback.  
**[Raw data callback]**
``` C++
void rawdataCallback(DepthCamera &dc, const Frame &frame, DepthCamera::FrameType c) 
{
    const ToFRawFrame *d = dynamic_cast<const ToFRawFrame *>(&frame);
    if(!d){
        std::cout << "Null frame captured? or not of type ToFRawFrame" << std::endl;
        return;
    }
    short phaseFrame[60*80];
    memcpy((char *)phaseFrame, (char *)d->phase(), sizeof(short) * d->size.width * d->size.height);
    //short amplitudeFrame[60*80];
    //memcpy((char *)amplitudeFrame, (char *)d->amplitude(), sizeof(short) * d->size.width * d->size.height);
    //char ambientFrame[60*80];
    //memcpy((char *)ambientFrame, (char *)d->ambient(), sizeof(char) * d->size.width * d->size.height);
    //char flagsFrame[60*80];
    //memcpy((char *)flagsFrame, (char *)d->flags(), sizeof(char) * d->size.width * d->size.height);
    printOutFrameInfo(phaseFrame);
}
```
Following is descriptions about 4 types of data in callback function:
* **phase**  
The computed phase for each pixel is proportional to the distance of the corresponding object in the scene. For a phase varying from 0 π to 2 π, the distance varies from 0 to R .At this configuration, the phase of 2 π is typically represented by a full 12-bit code, and R = 4. Which means that phase value varies from 0 to 4096, and the distance(meters) is ![equations](https://github.com/pointcloud-ai/DepthEyeSdk/blob/master/wiki_image/CodeCogsEqn-2.png)
* **amplitude**  
Amplitude data represents the signal received from active light source, which means the amplitude of the received signal at each pixel. If the amplitude is higher, signal amplitude is higher and thus the phase SNR is higher.
* **ambient**  
Ambient data are the ambient light from the environment, which means an indicator of the non-modulating component of voltage on the pixels. Ambient data are the sum of the ambient light, pixel offsets, and the non-demodulated component of the ToF illumination. The output ambient data values decrease with increase in voltage. Therefore, near-zero values indicate pixel saturation.
* **flags**  
Flags[3:0] indicate important pixel data reliability parameters. The flags are described as followed:   

| **FLAG BIT** | **DEFAULT**                                |
|:---------|:-----------------------------------------------|
| Flag[3]  | 0 = No pixel saturation 1 = Pixel is saturated |
| Flag[0]  | Reserved. Set to 0.                            |
| Flag[1]  | Frame counter[1]                               |
| Flag[0]  | Frame counter[0]                               |  

**[Point Cloud Callback]**
``` C++
void pointcloudCallback(DepthCamera &dc, const Frame &frame, DepthCamera::FrameType c) 
{
    const XYZIPointCloudFrame *d = dynamic_cast<const XYZIPointCloudFrame *>(&frame);
    if(!d){
        std::cout << "Null frame captured? or not of type XYZIPointCloudFrame" << std::endl;
        return;
    }
    memcpy((char *)XYZpointCloutQueue, (char *)d->points.data(), sizeof(IntensityPoint)*d->points.size());	
    printOutFrameInfo((float*)XYZpointCloutQueue);
}
```
In point cloud frame, the [X, Y, Z, I], (x,y,z) represents the point locations in Cartesian coordinate system while (i) represents the intensity values of the point.
#### Start streaming:(Required)
``` C++
depthEyeSys.start();
```
#### Disconnect and Stop:(Required)
``` C++
depthEyeSys.disconnect();
depthEyeSys.stop();
```