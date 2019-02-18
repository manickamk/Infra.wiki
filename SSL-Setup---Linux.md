`openssl req -new -newkey rsa:2048 -nodes -keyout server.key -out server.csr`

vim /etc/httpd/conf.d/ssl.conf

 AddTrustExternalCARoot.crt

 COMODORSAAddTrustCA.crt

 COMODORSADomainValidationSecureServerCA.crt

 Server.crt

 Server.csr

 Server.key
