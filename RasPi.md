## Raspberry Pi | Pi-hole
I’ve heard of Raspberry Pi long before I bought one. I just never had the desire to go out of my way to get one. After hearing from my friends at QUT and what they were doing with their Pis, I started to gain a stronger interest. In one of my clubs, Code Network, there was a series of workshops to introduce people to the hobby of homelabbing via Raspberry Pis. That was when I got a practical lesson in the hardware. A couple of days later, I had one being delivered to my doorstep.

I started by figuring out what I wanted to do with the device. After consulting with the the people I share a roof with, I decided on something practical that would help everyone: Pi-hole. Pi-hole is a robust network-wide ad-blocker that can run on almost anything. Because of this, I bought the Raspberry Pi 4 Model B with 4GB of RAM.

To begin, I mostly copied what I did in the [Homelab workshop](https://github.com/wongy123/CNHomeLabWorkshop): install the Raspberry Pi Imager, plugged a MicroSD card into my computer, selected Raspberry Pi OS Lite as my operating system, edited some settings (most importantly enabled SSH), and overwrote the SD card. With that set up, I could now slot in storage device into my new Pi. Upon startup I ran `sudo apt update && sudo apt upgrade -y` it and `sudo apt autoremove -y` to remove any unnecessary packages.

![Image of my RasPi running.](Assets/image03.jpg)

From here, all I did was follow the [docs](https://docs.pi-hole.net/main/). I executed `curl -sSL https://install.pi-hole.net | bash` to install Pi-hole, updated it with `pihole -up`, and reserved a static IP address in my router. When the pop-up exclaiming "Installation Complete!" appeared I took note of what it said so that I could log into the admin portal at http://pi.hole:80/admin. Here I reviewed all the options and updated the default lists. Afterwards I set my router's DNS to my Pi-hole device, rebooted it, and checked the logs in the admin portal and `nslookup google.com` to see if it works.

![Image of my Pi-hole admin portal.](Assets/image02.png)

I don't remember why, but I had a link to a [reddit comment](https://www.reddit.com/r/pihole/comments/18bz80p/comment/kc7jy74/) saved so I'll add it here for posterity. Maybe it'll help future me if I revist this project.