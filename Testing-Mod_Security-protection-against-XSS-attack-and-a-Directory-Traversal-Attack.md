# XSS
* I opened a browser and request a simulated bad page from my server with the <script> tag (used in XSS attacks), for mod_sec to flag.

![image](https://github.com/RigPig/Personal-Learning/assets/90580134/b2bd017d-b591-4120-b1cf-7ff493d5f29b)
* In the modsec audit log, I can see how it was blocked according to its ruleset
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/9a2403d4-ee75-4764-9733-8322d74372d4)
# Directory Traversal
* I simulated a directory traversal attack by trying to reach my web servers root directory and move two directories up from root to access 'boot', the heart of my web server. 

![image](https://github.com/RigPig/Personal-Learning/assets/90580134/05531a41-947f-441b-a929-dd40c341c553)
* In the modsec audit log, I can see how it was blocked according to its ruleset
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/db0b8d61-e38e-4d33-9423-a30605d14f8d)
