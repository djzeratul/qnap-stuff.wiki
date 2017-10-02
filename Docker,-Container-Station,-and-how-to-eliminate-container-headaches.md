QTS is able to manage Docker containers using their proprietary software client "Container Station". One thing that you may not know from the documentation is that Container Station installs Docker as a service that you can also run via the command line. 

On paper, QNAP describes the Container Station as follows: "[It] exclusively integrates LXC and Docker® lightweight virtualization technologies, allowing you to operate multiple isolated Linux® systems on a QNAP NAS as well as download apps from the built-in Docker® Hub Registry". However, the setup tool leaves much to be desired in terms of flexibility and usability.

### Images and Helpful Links
Any Docker image that is in the Docker Hub can be set up on the QNAP, there are tons of openly contributed images and you can spin your own by using a base image and modifying it to your needs. Tons of tutorials on this are already on the internet, so I don’t want to reinvent the wheel too much. Here are a few helpful links to get you started.

### Installing Container Station
In order to begin using Container Station, you first need to download the App from the App Center. Open App Center and fo a search for "Container Station, it should show up in the area below.

![appcenter](https://github.com/djzeratul/qnap-stuff/blob/master/images/appcenter-container-station.png?raw=true)

Once Container Station is installed, you will gain the ability to use the docker commands from the command line.

### Using Container Station GUI
Container Station GUI is the easiest way to set up Docker containers. However, it doesn’t provide the flexibility and repeatability of spinning up containers from the command line. I suggest the command line method, but I want to cover both. If you want to jump to the command line section, [click here](https://github.com/djzeratul/qnap-stuff/wiki/Docker,-Container-Station,-and-how-to-eliminate-container-headaches#command-line-usage-of-docker) to go there now.

#### GUI Overview
To begin using the GUI, open the application from your home screen on QTS or use the hamburger menu to find it in your apps list. When you open Container Station, you'll be sent to the "Overview" page. This will show a list of all your currently installed containers, with indicators of their network usage and whether they are running or not. Your list will be empty if you haven't started any containers yet.

![container-overview](https://github.com/djzeratul/qnap-stuff/blob/master/images/container-station-overview.png?raw=true)

#### Creating a Container using the GUI
To start creating a container, you can navigate to the "Create Container" tab of the UI. This will populate a list of "popular" Docker/LXC containers, but it also has a search box for you to look for the specific app you are looking for. There may very well be many different versions of a web application distributed by multiple sources, so you may want to do some research first on the specific container you want to use. Most of us just try out a bunch until we find one we like, some people prefer a specific base image such as Ubuntu or Arch Linux so they go with whichever one uses that base. Do a bit of research before you spin one up to see which ones are popular or which ones may have known issues, so you can be confident it meets your needs later.

![container-add](https://github.com/djzeratul/qnap-stuff/blob/master/images/container-station-add-container.png?raw=true)

### Command Line Usage of Docker
Many people, including me, prefer to spin up containers using the command line via SSH. This allows you to easily set environment variables and mounted volumes using text rather than clicking through the clunky GUI and losing settings when navigating the interface. One example that often happens--if you set a network device to be bridged, give it a static IP address, switch tabs to add volume mounts, and then click start container, the IP address will have magically switched back to the default IP address of whichever network adapter you bridged it from, and create a duplicate IP conflict.