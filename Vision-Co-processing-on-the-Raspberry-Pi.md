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