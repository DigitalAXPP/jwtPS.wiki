# RSA
Creates a RSA private key with a length of 3072 bits.
```
openssl genrsa -out private-key.pem 3072
```
# ECDsa
## SHA256
Creating a ECDsa SHA256 key in PEM format
```
openssl ecparam -name prime256v1 -genkey -out private-key.pem -noout
```
To create an ECDsa key in DER format, include `-outform DER` as by default PEM is created
```
openssl ecparam -name prime256v1 -genkey -out private-key.der -outform DER -noout
# To convert the SEC1 key to PKCS8
openssl pkcs8 -topk8 -nocrypt -in private-key.der -inform DER -out <path to output-pkcs8-der> -outform DER
```
## SHA384
Creating a ECDsa SHA384 key in PEM format
```
openssl ecparam -name secp384r1 -genkey -out private-key.pem -noout
```
## SHA512
Creating a ECDsa SHA512 key in PEM format
```
# Note that the typo in secp521r1 is a mistake within OpenSSL
openssl ecparam -name secp521r1 -genkey -out private-key.pem -noout
```