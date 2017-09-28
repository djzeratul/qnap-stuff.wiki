The QNAP App Center contains a lot of QPKGs that contain installable packages that will run as services on the QNAP. This is great for some applications, but not so great for others. Here are some of the QPKGs I run, some of the Docker images I run, and why.

## QPKGs
### Container Station
This is a given, since it has to be installed for Docker to work ;)

### Hybrid Backup Sync
This allows you to sync files to Google Drive, which can be encrypted. This limits you to using the Hybrid Backup Sync to decrypt the files, and rclone may be better for your needs, but since I needed to sync to my G Suite quickly I just set this up to link to my Drive and back up the entire contents of my QNAP encrypted to the cloud. To see how to set this up, click here to go to the Hybrid Backup Sync page.

### QTS SSL Certificate
This lets you install a Let's Encrypt SSL certificate that will allow you to use a CA-Signed SSL certificate over HTTP and FTP. It is basically a must for reverse proxying over HTTPS and accessing QTS remotely over HTTPS without the "not secure" messages from self-signed SSL certs. Click here to go to the Security page where I detail SSL setup.

### CodexPack
This is the QNAP-built version of ffmpeg that is compiled to use Intel Quick Sync Video hardware acceleration when doing video conversions. Note that this ffmpeg will not work outside of QNAP utilites and other command-line usage, so it won't work with Plex.

### Malware Remover
There are a ton of active malware exploits for QNAP including ones that make non-encrypted copies of your information to be accessed via a web client, ones that mine bitcoin and other cryptocurrency in the background, and ones that try to encrypt your data and hold it hostage (ransomware). The Malware Remover is the last-line of defense against these threats, and only works once they have actually made it into your system. Follow this link to the Security page where I outline how Malware Remover works and other things you can do to prevent malware from being installed.

### Plex Media Server, PlexPy
You can run this as a docker image, but you lose the ability to use hardware acceleration since it becomes virtualized. Plex Pass has a QNAP-specific QPKG that uses Hardware Acceleration, I recommend it when using these lower-power NAS systems as you can easily get up to 3 streams of 1080p transcodes out of it. PlexPy allows you to gather statistics on Plex usage.

### NZBGet, QSonarr, Radarr
The QPKG for NZBGet is easy and works well. Dockerizing a download client means you need to set up remote path settings and it also becomes unable to communicate with any of the other devices on your LAN without setting up bridging, so this is the simplest way and it works fine. Sonarr and Radarr are web apps to automate TV and Movie downloads, respectively. The QPKGs for these require QMono. All are available from [https://www.forum-nas.fr/viewforum.php?f=21](https://www.forum-nas.fr/viewforum.php?f=21)

### Qnapware
This allows you to install entware packages, I use it for command line tools such as htop and vim.

### NZBHydra and Jackett
NZBHydra and Jackett allow you to search all your NZB/Torrent indexers from one central location. Dockerizing this client means it becomes unable to communicate with any of the other devices on your LAN without setting up bridging, so this is the simplest way to set it up and it works fine.

### Filebot, QJDK8
Filebot helps organize your media, it is Java based so it requires QJDK. I use filebot via shell scripts to script artwork downloads for Kodi.