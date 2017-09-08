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

Once you've done that, you'll want to install a few things, git, Java and dos2unix.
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
> //ext.buildtype = "arm-raspian" >
Remove the two slashes at the beginning of the line, your file should now look like this: ![Picture](https://s3.amazonaws.com/screensteps_live/image_assets/assets/000/315/716/original/2fb99cf9-0931-45ea-b29c-4d3dfa7a1a5a.png?1484866530)
Just not as colorful.