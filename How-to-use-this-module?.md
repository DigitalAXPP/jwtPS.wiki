The module can encrypt the JSON content for **HMAC**, **RSA**, **ECdsa** and **Pss**.
The general structure of a JWT is `header.claimset.signature`. The signature encrypts the `header.claimset` with the secret and the encryption method you selected. The whole token is converted to base 64 in URL format.

## If you don't want to provide a header
There are a few tasks you need to complete.
1. Create your claim set

You are free to provide a hashtable with basically any content. Registered claim set keys are:
- iss (issuer)
- exp (expiration time)
- sub (subject)
- aud (audience)
- nbf (Not Before)
- iat (Issued At)
- jti (JWT ID)
An example claim set may be:
```powershell
$claim = @{
  aud = "jwtPS"
  iss = "DigitalAXPP"
  sub = "RS256 Test"
}
```
2. Create your algorithm

The algorithm consists of two parts: the hash function (SHA256, SHA384, SHA512) and the algorithm (HMAC, RSA, ECdsa, Pss)
```powershell
$hash = [jwtTypes+encryption]::SHA384
$algorithm = [jwtTypes+algorithm]::PSS
$alg = [jwtTypes+cryptographyType]::new($algorithm, $encryption)
```

3. Provide your secret
You have two options for the secret. You can either provide the path to the key or the content of the key.
Important to know is that when you want to use the content, you need to `-join` the string content.
```powershell
$content = (Get-Content -Path $key) -join ""
```

Finally, you provide all the bits and pieces to the function.
```powershell
$jwt = New-JWT -FilePath $key -Algorithm $alg -Payload $claim
```

## If you want to provide a custom header