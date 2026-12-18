## ssl sertificate oluşturma
```
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 1 -nodes \
  -subj "/CN=my-ip" -addext "subjectAltName=IP:my-ip"
```
