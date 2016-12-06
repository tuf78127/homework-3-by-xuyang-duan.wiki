Welcome to the homework-3-by-xuyang-duan wiki!

1. project objective  and what you expect to see.

Make Raspberry Pi artificially intelligent! I expected to see if AlexaPi 7 can quickly answer any type of questions.

2. list of components/software needed
a. raspberry pi
b. 32 gig micro SD card
c. powered speakers
d. usb microphone
e. a button
f. the code
g. sudo apt-get install python-pip git
sudo pip install cherrypy
sudo apt-get install python-memcache mpg123, git clone https://github.com/sammachin/AlexaPi.git or I like clone https://github.com/lennysh/AlexaPi, cd AlexaPi/
 sudo ./setup.sh

3. setup procedure
a. go to developer.amazon.com. Type IP address of raspberry pi(http://10.109.31.35:5000) for Allowed Origins and (http://10.109.31.35:5000/code). Then, type Security Profile ID (amzn1.application.dc744a838ce14366a1099dfdd5bab516), Client ID (amzn1.application-oa2-client.864e47cddfa34609bca43812bd52088c) and Client Secret (41147c61062bcbd10eb2f0957b093b0455075a8d9e9172b3546d193431a5a134)
b. sudo reboot
c. Go to a browser type http://raspberry_ip:5000 and see what happen on your raspberry pi, then reboot the raspberry Pi
d. type nano alexa.sh
   result=`ps aux | grep -i "main.py" | grep -v "grep" | wc -l`
   if [ $result -lt 1 ]
   then
   sudo python /home/pi/AlexaPi/main.py &
   fi
   crontab -e 
* * * * * sh /home/pi/alexa.sh
e. connect button between GPIO 18 and GND.
f. You should now be able to boot your Pi and hear a voice say “Hello”. Once you hear this, you can press and hold the button and ask Alexa a question! 
4. summary and FAQ
Summary: I think it is very interesting service. However, people may think it is useless service because it can't proceed some commands like "turn off the lights." However, it might be useful for people who in office because they can ask a question like " how is the weather today", " what's my schedule today".

FAQ:what should I do if I don’t hear the voice of "hello" after a while
Answered: I may have to SSH in and manually run the script. Just ssh in to the Pi and run.

















