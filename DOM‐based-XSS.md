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

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/e8dc72b8-19e4-4702-abfc-ed9e57793071)

In the Body section, add the following malicious iframe:

<iframe src="https://YOUR-LAB-ID.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/678cbc77-6bac-44ec-bb6d-646c60b74e58)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/1cffc954-8a53-4ea7-bac9-418aa5549e7c)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/68f8a25b-7742-40f8-a7d8-8a3aa633475f)

# Reflected XSSinto attribute with angle brackets HTML-encoded

This lab contains a [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search blog functionality where angle brackets are HTML-encoded. To solve this lab, perform a cross-site scripting attack that injects an attribute and calls the alert function.

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/7371343a-7a4c-4df8-b0d9-078d4a75c899)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/d7ab4564-a067-4e42-98c3-242265c36aeb)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/3173860d-3add-40ba-a2d4-ee4e6be8fe9c)

# Stored XSS into anchor href attribute with double quotes HTML-encoded

This lab contains a [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search query tracking functionality where angle brackets are encoded. The reflection occurs inside a JavaScript string. To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the alert function.

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/ff84d5cb-4e3f-4611-be5e-4bd3eb86d153)

we have posted a fake comment and save the response .if we click on the user name we will be rediected to the url that we specified in the website box.
![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/6e31c3c5-8d24-4dcf-b8fd-f129b3adf39e)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/3c982ece-8357-4338-acb1-b274b8235b66)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/845fd35c-38d0-42b0-a53c-8c2373b8decc)

# Reflected XSS into a JavaScript string with angle brackets HTML encoded
This lab contains a [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search query tracking functionality where angle brackets are encoded. The reflection occurs inside a JavaScript string. To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the alert function.

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/f6e74477-51af-4982-99c2-afd7db7d8aee)

while we enter a alphanumeric value into the search box it considers it as  string which we intent to break.

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/5e76dda1-99f3-48fe-8040-5c7ca9f4f6a3)

following payload to break out of the JavaScript string and inject an alert:

'-alert(1)-'

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/84f608a6-37f7-4c9a-ace6-90956f50cd31)

as we give the js it takes it as script and gets executed

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/da4649b8-108f-4b2a-b1b9-4029dc516860)


# DOM XSS in expression with angle brackets and double quotes HTML-encoded

This lab contains a [DOM-based cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/dom-based) vulnerability in a AngularJS expression within the search functionality.

AngularJS is a popular JavaScript library, which scans the contents of HTML nodes containing the ng-app attribute (also known as an AngularJS directive). When a directive is added to the HTML code, you can execute JavaScript expressions within double curly braces. This technique is useful when angle brackets are being encoded.

To solve this lab, perform a cross-site scripting attack that executes an AngularJS expression and calls the alert function.


Enter a random alphanumeric string into the search box.
![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/21de68c6-0f1b-42fa-a929-e3de1fc34edf)

View the page source and observe that your random string is enclosed in an ng-app directive.
![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/24bdc308-1bd8-4b11-8a1c-62da899f6f2f)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/7ef6f9a2-41d6-4ea6-9a4e-515140a32491)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/e6b26619-bf67-433a-9d3f-df32e8061274)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/6701a819-4a74-4433-8177-2752f385321d)



