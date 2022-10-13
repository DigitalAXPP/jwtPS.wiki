A Json Web Token ([JWT](https://www.rfc-editor.org/rfc/rfc7519)) is a secure messaging method. A JWT can be used to either authenticate a user or to transmit a message and ensure that the message has not be tampered with. A useful website to check your JWTs is [jwt.io](https://jwt.io). You find there a list of libraries for most programming languages and you can also verify whether your JWT signature is valid.

A JWT can be divided in three parts and is BASE64 encrypted. I take the example from jwt.io with the signature secret `$up@erSe(re!`.
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.grqREe-YG6jN9ZuZdr1vHwdJ-3f4CxgnihYhmvFxAXs
```
The header `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9` translates in our example to:
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```
The header always contains a key with the `typ` which is always `JWT` and the algorithm (`alg`). This library supports **HMAC**, **RSA** and **ECDsa**.
The claimset or payload is the information which should be transferred to the receiver. In our scenario, the claimset in BASE64 is `eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ` and in JSON format it is:
```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022
}
```
Finally, the signature is the encrypted output of the concatenation of `header.claimset`. The purpose of the signature is to either verify the body has not been altered while it was in motion or the sender knows or possesses the secret which encrypts it.
