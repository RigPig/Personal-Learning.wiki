# ## To Start:

Setting up a basic CentOS ISO in vmware workstation to act as my CA.

My other basic apache server acting as the client requesting a certificate.

## **Preparing my CA server**
* basic prep
- Normal VM setup, assigning a root password and networking the box
- Since I will be secure copying files like the CSR and certificate between my two servers, I add a user to be able to do this
- get an IP with dhclient, allow listening / firewall for SSH port 22. 
* file system prep
- In the default CA directory '/etc/pki/CA' i'm making a file for the CA to keep track of certificates, index.txt. I assigned a serial number of 1000 so my CA can assign serial numbers to certificates.
![image](https://github.com/RigPig/Personal-Learning/assets/90580134/8edf31fc-9e2e-4d22-ae85-bde8382cf81d)

_Always remember that a CA needs parameters to be met and files to be initialized for proper issuance and management of certificates._

## **Using OpenSSL for keys and certificates**

- openSSL is a software library for everything cryptography
- I am making my CA's private key "openssl genrsa -des3 -out private/cakey.pem 2048" 

1 '-des3' to use Triple DES as the encryption algorithm 

2 '-out private/cakey.pem' to store the key in file cakey.pem

3 '2048' key length of 2048 bits

- I am making my CA certificate "openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem" 

1 'openssl req' creating a CA certificate

2 '-new' specifying a new certificate request

3 '-x509' specifying a self assigned cert

4 '-days 365' the validity period

5 '-key private/cakey.pem' specifying the private key I just made

6 '-out cacert.pem' the CA cert output file

## **Creating the cert request on my web server**

- on my web server, I am making a private key and a CSR request
- 'openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr'

1 'openssl req' generate a private key and a CSR file
2 '-newkey rsa:2048' generates a private key length 2048 bits 
3 '-keyout websrv.key' the private key will be this file output
4 '-out websrv.csr' the CSR output file

## **Signing the certificate and getting it to my web server**
- SCP'd the csr file to my CA server
- On my CA server, I ran issue a cert with 'openssl ca -out websrv.crt -infiles websrv.csr'

1 'openssl ca' to sign the cert
2 '-out websrv.crt' the certificate output file
3 '-infiles websrv.csr' the CSR that is being signed

-SCP'd the certificate file to my web server

