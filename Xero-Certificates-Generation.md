### Steps to generate new BookingBug certificates

1. Follow Xero instructions to download .p12 from browser
2. Follow this link http://developer.xero.com/documentation/getting-started/partner-applications/#certificates to generate private key and pem files
3. openssl pkcs12 -in data/xero_2016_2017/bookingbug_xero_2016_2017.p12  -clcerts -nokeys -out data/xero-entrust-cert.pem
4. openssl pkcs12 -in data/xero_2016_2017/bookingbug_xero_2016_2017.p12 -nocerts -out data/bookingbug-privatekey.pem
5. openssl rsa -in data/bookingbug-privatekey.pem  -out data/xero-entrust-private-nopass.pem
6. openssl rsa -in data/bookingbug-privatekey.pem  -out data/bookingbug-privatekey.pem 
7. openssl req -new -x509 -key data/xero-entrust-private-nopass.pem -out data/publickey.cer -days 365
8. Upload data/publickey.cer to Xero Partner app
9. TEST!!!