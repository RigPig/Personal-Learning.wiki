The module works by creating an internal dynamic table of IP addresses and URIs as well as denying any single IP address from any of the following:

* Requesting the same page more than a few times per second
* Making more than 50 concurrent requests on the same child per second
* Making any requests while temporarily blocklisted

If any of the above conditions are met, a 403 response is sent and the IP address is logged. Optionally, an email notification can be sent to the server owner or a system command can be run to block the IP address

# Installing mod_evasive
* Install EPEL repo, allows for creation, maintaining and managing of open source add-on software packages for enterprise linux
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/0e096c53-69e8-4e0c-a411-3e4b9d57dd8f)
* Installing mod_evasive module
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/6539606f-05ec-4adc-baff-7e9c411c30cb)
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/d73f17f5-a529-4d2e-b610-411be3ee1b5f)
# Testing mod_evasive
* I will be using a perl script, test.pl, written by the mod_evasive devs. It is installed in location:
/usr/share/doc/mod_evasive-1.10.1/test.pl
* This test script will request the same page from my apache server 100 times in a row to trigger mod_evasive. I execute the script:
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/fa870143-3900-4671-a73d-2d98c48b1c4e)
* 100 requests are made to my web server and are all denied
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/623d4063-fcbb-4ae2-a6ff-1b32849c092a)
* We can see in the log files that a possible DoS attack is indicated, and mod_evasive blocks the IP.
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/59504465-8519-428e-8c6c-103d53180704)
# Customizing mod_evasive
* mod_evasive can be easily customized through the mod_evasive.conf configuration file
1. DOSPageCount
* DOSPageCount sets a threshold of how many times a client IP can load a single page during the DOSPageInterval.
2. DOSSiteCount and DOSBlockingPeriod
* Specifies threshold for number of requests an IP can make to my server within a specified time frame before it is considered sus and is blocked
* Similar to DOSPageCount, defines the duration for which an IP will be blocked from accessing my server after exceeding the 'DOSSiteCount' threshold
* To test this, I am changing the DOSPageInterval from 1 second to 20 seconds. Reloading my web server page more than twice in 20 seconds will blacklist the IP.

![image](https://github.com/RigPig/Personal-Learning/assets/90580134/5e603c1c-5195-40cb-a8f3-e653beffbef3)
* To end off, I will configure it so that if someone sends more than 50 requests to my web server (DosSiteCount) in 1 second (DoSSiteInterval) the IP will be blacklisted.
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/767663a1-4035-40d5-9dcf-9e38ab51e690)

