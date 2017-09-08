# Welcome to the rabbit hole! #
This is a guide on how to get vision code running on a raspberry pi as a co-processor. Vision programming is really difficult on its own, but doing so on a raspberry pi things get really hairy. Luckily, I did most of the hard work, figuring out how the basics work. So, let's take a dive down the rabbit hole.


## Getting the pi setup ##
So the first thing we're going to do is install the base OS: raspbian on the raspberry pi. If you don't know how to that, please follow [this article.](https://www.raspberrypi.org/documentation/installation/installing-images/)

I'd recommend trying to get ssh setup on the raspberry pi, but you'll need to connect it to a display and a keyboard to enable it. [Follow this for more info](https://www.raspberrypi.org/documentation/remote-access/ssh/)

Once you have raspbian installed, make sure you update all your packages.
```
(While you're connected to the internet on the raspberry pi)
sudo apt-get update
sudo apt-get upgrade
```

Once you've done that, you'll want to install a few things, git, Java, and dos2unix.
```
sudo apt-get install git oracle-java8-jdk dos2unix
```
Accept the download, and let it install.

Once you've done that, go ahead and clone the git repo for running GRIP on a coprocessor
```
git clone https://github.com/wpilibsuite/VisionBuildSamples.git
```
Then if you type ``` ls ``` into your console, you should see a new folder called **VisionBuildSamples**.

Now that you have the main package, time to install all the dependencies you need. Go ahead and change your directory to the folder you need.
```
for Java code: cd VisionBuildSamples/Java
for C++ code: cd VisionBuildSamples/C++
```
Then, once you're in your directory: we'll go ahead and build the base project. The first thing you want to do is change the heading on the gradelw file to Unix.
```
dos2unix gradelw
```
Now your Linux OS will understand the file, but we need to specify what OS we're going to build on. Go ahead and edit the file ``` nano build.gradle ``` and find the line that says:
> //ext.buildtype = "arm-raspian"

Remove the two slashes at the beginning of the line, your file should now look like this: ![Picture](https://s3.amazonaws.com/screensteps_live/image_assets/assets/000/315/716/original/2fb99cf9-0931-45ea-b29c-4d3dfa7a1a5a.png?1484866530)
Just not as colorful.

Once you've done that, it's time to build the base project to install dependencies.
```
./gradelw build
```
Hopefully, when you run this, you'll get your project build.


## Time to write your vision code ##
Now that you have your raspberry pi ready to take your vision code, it's time to make your vision code using grip. The WPILib website already has a decent guide to this, so start out by reading the [introduction article](https://wpilib.screenstepslive.com/s/4485/m/24194/l/463566-introduction-to-grip). Then go ahead and learn about [game specific programming](https://wpilib.screenstepslive.com/s/4485/m/24194/l/683625-processing-images-from-the-2017-frc-game), and once you're done [generate the code](https://wpilib.screenstepslive.com/s/4485/m/24194/l/672730-generating-code-from-grip). When exporting the code, **make sure _NOT_ to use the VisionPipeline!**

Now go ahead and put your newly generated code onto a flash drive and let's get ready to put in onto the pi.


## Changing the code ##
The first thing you want to do is decide whether you want to have the camera connected to the raspberry pi, or the roboRIO. I'd personally recommend connecting it to the pi.
### Connecting the camera to the pi ###
This is the easier and more viable option. What you want to do is go into the source code
```
For Java: src/main/java/Main.java
For C++: src/main.cpp
nano [pathfile]
```

Then, go ahead and remove the comments for the **"USB Camera"** section. Your code now grabs the code from the camera connected to the USB of the raspberry pi.

### Connecting the camera to the roboRIO ###
This is the option I myself have not tried, so if you feel it's the better option you're mostly on your own.
First, you want to start an mjpeg-stream from the roboRIO, so you can access it on the RIO.
Then, you want to go back to the raspberry pi and edit the source file
```
For Java: src/main/java/Main.java
For C++: src/main.cpp
nano [pathfile]
```

Remove the comments on the HTTP camera section, and insert the URL for the stream from your roboRIO: ``` http://roborio-####-frc.local:@@@@/?action=stream ``` for the #'s, you want to put your team number. And for the @'s, you want to have the port you specified in your robot code for the mjpeg-stream.

### Adding your vision code ###
You want to copy your grip generated file into your source directory **(found above)**.
Then, dependant on your language, you want to add some code to use the grip generated code.
**For Java:**
Add the following before the while loop:
``` GripPipeline pipe = new GripPipeline(); ```
Add the following inside the while loop, at the end:
```
pipe.process(inputImage);

if(!pipe.filterContoursOutput().isEmpty())
{
	//Publish values here
}
```

**For C++**
I apologize, but I can't give you what code you're supposed to put in there, my team uses Java, but you can look at the Java code and try to make it work in C++. Good luck!


## Adding network tables to your vision code ##
So you get your values from the vision code, but it's probably nice to have them in the robot code. To do this we'll use network tables. Near the top of your program, after the declaration of your main function, add a new network table object. 
``` NetworkTable table = NetworkTable.getTable("Vision"); ```
That creates a folder called **Vision** in the network table, use this same line in the robot code to get from that same table.

Now that you've established the table, go back to what we put in the code last, back inside the while loop. Then publish the values you get from your vision code.
```
//Publish values here
table.putDouble("X", r1.x);
table.putDouble("Y", r1.y);
table.putDouble("Width", r1.width);
table.putDouble("Height", r1.height);
```
Now your values we be published so your robot can read them, you simply need to use the **getDouble** function for network tables to get the numbers posted.

## Building your code again ##
Once you have all your programming done, it's time to build it again. Just follow the final steps of section 1.
```
./gradelw build
```
It should build successfully if not, check the errors and resolve them.

Now because this is sort of poorly written, the sh file for running your program isn't runnable. Go ahead and delete all output files except the zip, and unzip it
```
cd output
rm CameraVision-all.jar libopencv_java310.so runCameraVision
unzip CameraVision
```

Then you want to give global permission to the jar file
```
chmod 777 CameraVision-all.jar
```

## Making the vision program run on boot ##
Once you have a working vision program you need to use your system controller to make it run on boot. First go into your systemd folder in etc.
```
cd /etc/systemd/
```
Then, copy your runCameraVison into the folder.
```
cp ~/VisionBuildSamples/Java/output/runCameraVision ./
```
Now, create a service file in the system folder.
```
cd system
sudo touch runCameraVision.service
```

Then, edit the file
```
sudo nano runCameraVision.service
```
Then paste this into the file
```
[Unit]
Description=Vision Code
After=network.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi
ExecStart=/etc/systemd/runCameraVision

[Install]
WantedBy=multi-user.target
```
Once you've got that, go ahead and type into the console
```
sudo systemctl start runCameraVision
```
If that works, then you're almost done, type:
```
sudo systemctl enable runCameraVision
```
**You should be done, hopefully you made it!**