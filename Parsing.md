---
## JSON

JSON.**ObjectFromString**(_string,encoding=None, max_size=None_)

Converts a JSON-formatted string into Python objects, usually a fictionary

===
JSON.**ObjectFromURL**(_url, values=None, headers={}, cacheTime=None, encoding=None, timeout=GLOBAL_DEFAULT_TIMEOUT, sleep=0, follow_redirects=True, method=None, max_size=None_)

Retrieves the content for a given HTTP request and parses it as JSON-formatted content using the above method.

Parameters
- **url** (str) - The URL to retrieve content from.
- **values** (dict) - The URL to retrieve content from.
- **headers** (dict) - Custom HTTP headers to add to the request.
- **cacheTime** (float) - The maximum age (in seconds) that cached data should still be considered valid.
- **encoding**
- **timeout** (float) - The maximum amount of time (in seconds) that the framework should wait for a response before aborting.
- **sleep** (float) - The number of seconds the current thread should pause for if a network request was made, ensuring undue burden isn't placed on web servers. If cached data was used, this value is ignored.
- **follow_redirects** (bool) - Specifies whether redirects should be followed, or if an exception should be raised. If False, the framework will raise a RedirectError when encountering a redirected response.
- **method**
- **max_size**

===  

JSON.**StringFromObject**(_obj_)

Converts the given object to a JSON-formatted strong representation.

---