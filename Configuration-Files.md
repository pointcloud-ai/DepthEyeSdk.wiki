DepthEye SDK configuration files are of three types -

* Main configuration file
* Camera profile configuration file
* DML file

All configuration files are with an extension of ".conf". The format of a configuration file is same as the INI file format, with notable exceptions being

* Comments begin with '#' and not ';'
* Double-quoted values are not supported. However, spaces in values are supported without double quotes.

The conf file directory varies according to the system platform:
```
third_party/voxelsdk_ubuntu_3.13/share/voxel-0.6.7/conf/
third_party/voxelsdk_ubuntu_4.13/share/voxel-0.6.7/conf/
third_party/voxelsdk_osx/share/voxel-0.6.7/conf/
```

# Main Configuration File


This consists of top level information for starting up a board such as DML file name, firmware file name (if any), etc. The name of this file is expected to exactly match the name assigned by the C++ class which handles this board. For instance, DepthEyeH1CDK board has "DepthEyeH1CDKCamera" as the assigned name in its C++ class, and its main configuration file is named as "DepthEyeH1CDKCamera.conf". We provide a typical configuration here for reference.

## DepthEyeH1CDKCamera.conf

```
[observed_params]
tsensor = refresh:5

[core]
dml = OPT8320.dml
camera_profiles = DepthEyeH1CDKCameraH1ForSeed.conf, DepthEyeH1CDKCameraNormal.conf, DepthEyeH1CDKCameraLensOnly.conf
default_profile = 130
```
Here, the section 'core' consists of important information about

1. Camera profiles supported by this depth camera. This is via the key 'camera_profiles'.
1. Default camera profile is specified via ID of the required camera profile.
1. DML file name via 'dml' key.

The main configuration may consist of other keys and sections too which are board specific.

The 'observed_params' section is primarily for the benefit for voxel-viewer, which uses this information to periodically monitor some of the key parameters and checks for their validity. The format of this section is as follows.

1. Key name is to match exactly the name of the parameter to be monitor.
1. Value is a semi-colon separated list of settings for monitoring. Each setting is a colon separated key-value pair. Supported settings are as follows. Note that all these settings are optional.
1. 'refresh' with value being number of seconds. This is used to set the refresh rate for the parameter. Default value is voxel-viewer dependent.
1. 'valid' with value being two hyphen separated numbers. This represents valid range of numbers. Typically this is used to notify user when parameter value falls outside this range. If not specified, all values of the parameter are treated to be valid.


# Camera Profile Configuration File
A camera profile defines various calibrations and parameter values to be used for running a depth camera. This is a handy of choosing various modes of operation for a depth camera. For instance, a camera profile could be defined for short range of operation of a depth camera, while another one for long range. Similarly, indoor or outdoor, etc.

`A camera profile is active and usable only when its file name is given in 'camera_profiles' key of 'core' section in the main configuration file.`

The format of this flexible to support variety of possible profiles. A typical configuration is presented below.

## DepthEyeH1CDKCameraH1ForSeed.conf
```
[calib]
actual_distance = 1.0
coeff_sensor = -69
tsensor_calib = 47
tillum_calib = 0
phase_corr_2 = 0
phase_corr_1 = -237
phasecorrection = file:DepthEyeH1CDKCameraH1ForSeedPhaseOffset.bin

[defining_params]
unambiguous_range = 4
sub_frame_cnt_max1 = 2
intg_time = 20
frame_rate = 30.0

[global]
id = 130
name = H1ForSeed
parent = 129
```


This consists of four possible sections

1. global section. This defines top-level key-values which specify the camera profile. These are -

1. id - This is an integer between 1 and 254, which uniquely identifies a camera profile. Here the range 1 to 127, is reserved for hardware camera profiles (stored in depth camera hardware) and 128 to 254 is used for software camera profiles (stored in host system which is running the SDK).

1. parent - This represents the camera profile which is treated as parent to this camera profile. This applies specifically to the 'calib' section (calibration section) of camera profile. If a particular key requested in 'calib' section is not present in the current camera profile, then it is attempted to be fetched for its parent. Thus, it is possible to defining camera profiles which change only a few calibration parameters and refer to the rest from its parent.

1. Parent profiles can be cascaded, that is, parent camera profile can also have a parent.

1. 'parent' is optional, that is, you can have camera profiles without any parent camera profile.

1. name - This specifies user readable name for the camera profile.

1. defining_params section. This contains a set of parameter names and its values which identify this camera profile. In other words, the calibrations defined in this camera profiles are valid only when these defining parameters have the values mentioned in this section. This set of parameters could vary with different chipsets and boards.

1. params section. This is an optional section which contains a list of parameters which are to be applied when this particular camera profile is selected.

1. calib section. This is the main section which consists of various calibration parameters for achieving correct streaming data under the conditions meant for this camera profile (that is, short range/long range, etc.). The key-values specified in this section, could vary with what types of calibrations are supported by the current depth camera.

1. Most of these parameters correspond to real parameters of the depth camera, except for those which multiple values such as 'y_filt_coeff_f1', 'phase_lin_coeff0'. In those multi-valued cases, internally they would map to multiple 'actual' parameters in a natural way. For instance, the pair value (complex number) for 'y_filt_coeff_f1' maps to values for 'filt_coeff_y_re_f1' and 'filt_coeff_y_im_f1'.

1. This section also supports parameters with values as file names. Such values need to begin with 'file:'. The file specified here should be placed in configuration directory itself. Example: See 'phasecorrection' in the above example.

1. Per-pixel phase offset correction is specified in a '.bin' file with key-value in camera profile as mentioned above. Note that this has to be generated without any binning or ROI (region-of-interest) enabled. The format of the '.bin' file is as follows.

```
1. 2-bytes -- unsigned short integer for 'rows'
2. 2-bytes -- unsigned short integer for 'columns'
3. 2-bytes (Bit field) 
  ||---- 12-bits RESERVED ----||4-bits for dealiased phase mask used while calibrating||
4. Row-ordered per-pixel phase offsets as signed short integers (16-bit)
```

# DML file

DML file which follows XML syntax, is a way by which all parameters valid for a depth camera are specified.