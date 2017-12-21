### To get teacher api key
In a web view, the application receive this url scheme:

    window.location.href = "uniwebview://logged-in?api_key=" + apiKey;


On the other hand, student login send this info:

    window.location.href = "uniwebview://logged-in?url=" + studentUrl;


To check the user role, find api_key. If key is empty, you may find url.


### To get teacher information

**Endpoint:** https://api.lesson-time.com/v2/user  
**Method:** GET  
**Header**  
  - X-Auth: (string, required) - users key-auth

That's all yay!
