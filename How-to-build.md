
## SET VOXEL_SDK_PATH


|Plateform | SDK Path |
|- | :-: | 
|Ubuntu 14.04 |/third_party/voxelsdk_ubuntu_3.13|
|Ubuntu 16.04 | /third_party/voxelsdk_ubuntu_4.13|
|MacOs | /third_party/voxelsdk_osx|
 

Modify .bashrc to add SDK path：

`# vi /etc/profile`

`export VOXEL_SDK_PATH ="your_directory/third_party/voxelsdk_ubuntu_3.13"`

 
`# source /etc/profile`

`# echo $VOXEL_SDK_PATH `

## SET USB Driver
(For Ubuntu only)

`cp /third_party./udev/rules.d/72-DepthEyeH1CDK.rules /etc/udev/rules.d/`

`chmod a+x /etc/udev/rules.d/72-DepthEyeH1CDK.rules`

## Make

`$ mkdir build    `

`$ cd build/   `

`$ cmake ..`

`$ make ..`

You can get message as below : 

`[100%] Built target H1AsciiSample`

Plug the module and run it:

`./bin/H1AsciiSample`

You can see the result 👍 

```
  #@#@ @@#@@@#@@@@##@@@@@@#@##@@@@@######M                                      
   ##@#m#m@m@@@@@@@@@@@@#@@@@@mm@@@#@###MM                                      
  #@@m@#m@m@@@@@@@@@@mmm@@#@#@mm@@@@@##M                                     M  
 M #@om#@@m@mmom@mmmmmmm@@@@@mmm@@@@@#M                                       M 
  M#M@#@@mmmmm@mmmmmmmmmm@@@@mmm@m@@@#M                                         
  @# @m#@m@mmmommmmmmmmm@mm@mmmmmm@@MM                                M       M 
## #MM#@mm#m@moooomoooom@mmmmmmmm@@#M                                           
M@@M#m mmmmomomomoooooom@@mooommmm#M                          M       M   M     
@m@@#MM#mmmommomomooooommmmmomomm@#                        M  M  MM  # M      #M
mmm@ mM#m*mmmooomo*ooooo@@moommm@#                      MM   #MM  M M   MM   MM#
om@#mmM#mmm@omooooooooomm@mmoomm@#                     MMMM#MM ## M MM M   # M  
mm@@mmm@@mmmoom**ooooomm@mm@ooomm#M                  M####M@##@@####M#MMM # M@# 
m@@mmm@omomomoo***ooommommm@moomm@#                M#M#@###@@##@#@@@@ M## @ M   
o@@mmmo@@momoo*oo**ooommmmmmmmmmmm#              MMM###@##@##@@@@ # @m@@##@@ M  
o@m@mmomomoooooooo*ooommmmmm@mmmm@             M#####@@@@@@@@@@#@m@@o#@@@#M# M@#
mmooo@mmo*mmmoooomoommmomm@@m@@@            M###@#@@@@@@@@@m@mmmm@@mm##@###@##m 
@mmmm@mmm*omoommommmommm@mm@@#              #@@##@@@@@@mmomm@mmmmmmomM#@#M* @mm#
@moo@om*moooomoomooommm@@@m#               M@@#@m@@@m@mmmommoommm@omommMM@@ ommo
mmmmmommoooomomomommmmmmm#                  #@@@@mmmmmmmoooom@momoom@*mo@m@ommmm
m@mmoomoom*oooomooommm@                      @@mmmmmmmo@oooommm@oomm@*mmo#@oom@M
mo*omommmomommmomomm@   M##            M    M#mmmmom@m@m*omo**moo**mmoo@@mm##o# 
*momom@ooomoomomommmMMM@@             M@#     @m@mmmmoomomommmmmoooomm.**@mom*@ 
momom*ooomoomoooomommmm@        M   M#@@@@    #mmomommmmoo@oooom@*o o@ooomoo*mo,
mom*ommoooomommmmommm@   MM    #    M@mmm@@M  M@@m@omom*omooomoo@*m*o@omoo@oo*#m
mommooom*ooomoommoomm   #M   M@m    @@mmmmmmmmmmoomoo**oo*oom,o*o,mmmo@m@@*omm o
mmo*omooooo*oomoomoomm@m    #@@   M@momommmmmmmoo**ooo*mo*oo*o***.,mo*m@m,om*  #
mm@mommoooo*o*momooomoo@  M@@m#   #@mmommomoomoooooooooo**oo**,mm*oooommooM**o  
@mmooomoooo*ooooooommmommmmmmm#M#@@mmommmoomoooooomom*mmo*ooooo*@*m,o,*#o,moM@M@
@@m@mmmooooooooooommooommmmmmmmomomom@momomoo**oooomo*oo*mooo,oomm,,mo,o #,m  @ 
@@@mmmmmoooooooommmmomommmmmmmmmmommomoo@mmomoooooooo*oom*mo*mo*o*ooo.  ooo #om 
```