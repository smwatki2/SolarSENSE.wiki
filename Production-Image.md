We wanted to be able to create a production image of our software so that the users don’t have to go through a long and extensive install process in various stages, but rather are able to flash our software onto a microSD card, plug it into a raspberry pi, and have it just work.

I played around with various methods to clone an SD card with our software on it, and found these blog posts:
https://medium.com/platformer-blog/creating-a-custom-raspbian-os-image-for-production-3fcb43ff3630
https://www.howtogeek.com/341944/how-to-clone-your-raspberry-pi-sd-card-for-foolproof-backup/
However, these methods I found required that the SD you restore from has to be the same size and almost the same model, since it is making an exact replication of the disk partitions. I do not believe this is an appropriate solution, since we don’t want to limit our users to one highly specific SD card.

After more research and figuring out how to appropriately accomplish this task, the solution I came across and that I’m working towards now is to use the tool that the official Raspberry Pi team uses to generate their Raspbian operating system: https://github.com/RPi-Distro/pi-gen

My idea is to fork that repository so I can modify the scripts to add our software as part of the operating system, and then run our setup script on the first boot up. 

My forked repository is here:
https://github.com/smwatki2/pi-gen

