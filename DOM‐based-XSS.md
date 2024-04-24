 #DOM XSS in document.write sink using source location.search


This lab contains a [DOM-based cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/dom-based) vulnerability in the search query tracking functionality. It uses the JavaScript document.write function, which writes data out to the page. The document.write function is called with data from location.search, which you can control using the website URL.

To solve this lab, perform a cross-site scripting attack that calls the alert function.

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/4111be44-0a57-4ace-a3d8-5052e10bb782)

#DOM XSS in document.write sink using source location.search inside a select element

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/b808328e-978f-422b-bdcd-e2f514abe25f)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/8bb4f5e6-ca9e-4d91-be22-826f212c6f9f)

The innerHTML sink doesn't accept script elements on any modern browser, nor will svg onload events fire. This means you will need to use alternative elements like img or iframe. Event handlers such as onload and onerror can be used in conjunction with these elements. For example:

element.innerHTML='... <img src=1 onerror=alert(document.domain)> ...'

# DOM XSS in innerHTML sink using source location.search
![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/73181763-bd4b-4ce9-a19c-bee42d1c04cb)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/9a46fbd8-aa94-4f19-9a68-6fee775d0d61)

The innerHTML sink doesn't accept script elements on any modern browser, nor will svg onload events fire. This means you will need to use alternative elements like img or iframe. Event handlers such as onload and onerror can be used in conjunction with these elements. For example:

element.innerHTML='... <img src=1 onerror=alert(document.domain)> ...'

# DOM XSS in jQuery anchor href attribute sink using location.search source
This lab contains a [DOM-based cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/dom-based) vulnerability in the submit feedback page. It uses the jQuery library's $ selector function to find an anchor element, and changes its href attribute using data from location.search.

To solve this lab, make the "back" link alert document.cookie
![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/2f0a0ca9-356a-4992-b7f7-ad2cfc72bd57)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/044414c6-659b-4bab-8304-9bc0fcd27511)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/44ebe62d-06e3-49d3-8f3d-45d38961fb70)


# DOM XSS in jQuery selector sink using a hashchange event
This lab contains a [DOM-based cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/dom-based) vulnerability on the home page. It uses jQuery's $() selector function to auto-scroll to a given post, whose title is passed via the location.hash property.
![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/11d7c365-e4a2-44c7-be28-abf59aa19043)

