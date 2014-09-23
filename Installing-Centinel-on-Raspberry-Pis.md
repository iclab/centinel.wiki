### Installing Centinel on Raspberry Pis
When installing Centinel on an RPi, make sure you follow these steps:

1. install pip with `sudo apt-get install python-pip`
2. install requests with `sudo pip install requests`. Note that you *must* use pip, not apt-get because the apt-get package is version 0.2 and the current version is 2.4
3. install m2crypto with `sudo apt-get install m2crypto` because there is some issue with the m2crypto package when I list as a dependency.