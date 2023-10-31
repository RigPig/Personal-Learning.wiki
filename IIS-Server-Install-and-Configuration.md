##  I have a Windows Server 2012 VM I will be using to install an IIS web server
* Add Roles and Features
* Web Server IIS
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/e3ee7832-4d82-42d4-b2d0-8fb407e586e3)
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/e496a7ca-222b-4a93-aacd-2934b37f429c)
## Adding a website to the server in the IIS manager
* 
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/adbb2af1-08a5-4ef5-b86e-33d847c5afc4)
* I set the physical path to the site in c:\inetpub in a folder labeled "SEC260Site", relating to my class
## Configuring Anonymous Authentication
* I want to give users access to the public areas of my site without requiring a username or password. 
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/400b800c-6780-47ed-9936-211b79e7a2e0)
* I edit the anon auth credentials so IIS will run using the account that is currently specified on the property page for the application pool
## Setting default document
* I saved a simple .txt document as an .html document to the default path for the website I just made
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/d14ac119-fcb3-46de-a15c-8d973c22d53f)
* I added it as a default document in the IIS manager

![image](https://github.com/RigPig/Personal-Learning/assets/90580134/0b4fe424-4074-4450-873d-9bd5eac27a78)

** Setting up a basic website on IIS, configuring its authentication settings and specifying a default document is easy in Windows Server. This is a great foundational building block as I continue to work with different types of web servers across different operating systems. **

