# Welcome to the rabbit hole! #
Vision programming is really difficult on its own, but doing so on a raspberry pi things get really hairy. Luckily, I did most of the hard work, figuring out how the basics work. So, let's take a dive down the rabbit hole.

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