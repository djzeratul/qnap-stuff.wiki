QTS is able to manage Docker containers using their proprietary software client "Container Station". One thing that you may not know from the documentation is that Container Station installs Docker as a service that you can also run via the command line. 

On paper, QNAP describes the Container Station as follows: "[It] exclusively integrates LXC and Docker® lightweight virtualization technologies, allowing you to operate multiple isolated Linux® systems on a QNAP NAS as well as download apps from the built-in Docker® Hub Registry". However the setup tool leaves much to be desired in terms of flexibility and usability.

### Images and Helpful Links
Any Docker image that is in the Docker Hub can be set up on the QNAP, there are tons of openly contributed images and you can spin your own by using a base image and modifying it to your needs. Tons of tutorials on this are already on the internet, so I don;t want to reinvent the wheel too much. Here are a few helpful links to get you started.

### Using Container Station GUI
Container Station GUI is the easiest way to set up Docker containers. However it doesnt provide the flexibility and repeatability of spinning up containers from the command line. I suggest the command line method, but I want to cover both. If you want to jump to the command line section, [click here](https://github.com/djzeratul/qnap-stuff/wiki/Docker,-Container-Station,-and-how-to-eliminate-container-headaches#command-line-usage-of-docker) to go there now.

### Command Line Usage of Docker
Many people, including me, prefer to spin up containers using the command line via SSH. This allows you to easily set environment variables and mounted volumes using text rather than clicking through the clunky GUI and losing settings when navigating the interface. One example that often happens--if you set a network device to be bridged, give it a static IP address, switch tabs to add volume mounts, and then click start container, the IP address will have magically switched back to the default IP address of whichever network adapter you bridged it from, and create a duplicate IP conflict.