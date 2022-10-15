In the previous page, I mentioned that the parts of the JWT are base64 encoded. This is only partially correct as the original base64 string is slightly modified to fit the needs and limitations of a URL. Here is Wikipedia article for [BASE64 - URL appications](https://en.wikipedia.org/wiki/Base64#URL_applications).

These three changes must be applied to the BASE64 string.
* Replace `+` with `-`
* Replace `/` with `_`
* Omit `=`