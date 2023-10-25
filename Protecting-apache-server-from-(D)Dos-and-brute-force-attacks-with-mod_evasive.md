The module works by creating an internal dynamic table of IP addresses and URIs as well as denying any single IP address from any of the following:

* Requesting the same page more than a few times per second
* Making more than 50 concurrent requests on the same child per second
* Making any requests while temporarily blocklisted

If any of the above conditions are met, a 403 response is sent and the IP address is logged. Optionally, an email notification can be sent to the server owner or a system command can be run to block the IP address

# Installing mod_evasive
* Install EPEL repo, allows for creation, maintaining and managing of open source add-on software packages for enterprise linux
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/0e096c53-69e8-4e0c-a411-3e4b9d57dd8f)
