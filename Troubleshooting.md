## 401 Error
Check your request parameters

## Invalid JSON
Add a quotation mark literal to some values, because Maps do not support them by default, by '\"'

## Getting the response
All methods return a JSoup Element object, do Element.text() to get the pure text body of the response.

Errors should not be common, most commonly you will get a 401 error, which often times is due to human error. Any other problems open an issue on Github, I will try my best to answer the question as soon as possible.