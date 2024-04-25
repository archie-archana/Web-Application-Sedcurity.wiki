# Reflected XSS into HTML context with all tags blocked except custom ones

This lab blocks all HTML tags except custom ones.

To solve the lab, perform a attack that injects a custom tag and automatically alerts document.cookie

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/84e0134f-4bf7-4486-ba96-5ba2a87346e3)
Go to the exploit server and paste the following code, replacing YOUR-LAB-ID with your lab ID:

<script>
location = 'https://YOUR-LAB-ID.web-security-academy.net/?search=%3Cxss+id%3Dx+onfocus%3Dalert%28document.cookie%29%20tabindex=1%3E#x';
</script>
Click "Store" and "Deliver exploit to victim".


![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/f8407a69-f5b8-452f-99b0-bb5aed9c4521)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/ac3b8002-6889-4ed5-9b7c-fda8eba5a655)


![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/db811a46-c8ca-42a6-b2eb-5a0e39d41fc1)


# [Reflected XSS] in canonical link tag

This lab reflects user input in a canonical link tag and escapes angle brackets.

To solve the lab, perform a [cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) attack on the home page that injects an attribute that calls the alert function.

To assist with your exploit, you can assume that the simulated user will press the following key combinations:

ALT+SHIFT+X
CTRL+ALT+X
Alt+X
Please note that the intended solution to this lab is only possible in Chrome.

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/7a2d5ddc-5126-4066-ab4f-e1e0f76fd1f7)
# Reflected XSS into a JavaScript string with single quote and backslash escaped

This lab contains a [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search query tracking functionality. The reflection occurs inside a JavaScript string with single quotes and backslashes escaped.

To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the alert function.
![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/5b7dcb8b-96cf-4308-b768-d397756e1b1f)


![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/95f10180-ed5e-4f9b-975a-0b90340f4de0)

# Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped

This lab contains a [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search query tracking functionality where angle brackets and double are HTML encoded and single quotes are escaped.

To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the alert function.



![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/9a5c93e8-1143-4fb2-8150-d48fd0bd3449)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/92a43324-b55c-4e7a-831b-27ac4baa710e)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/9e024654-6c2d-4d4a-b2dd-55da7162b7a8)


# Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped

This lab contains a [stored cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/stored) vulnerability in the comment functionality.

To solve this lab, submit a comment that calls the alert function when the comment author name is clicked.
![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/957b3b92-f312-498e-ac84-22c866b31a20)
Repeat the process again but this time modify your input to inject a JavaScript URL that calls alert, using the following payload:

http://foo?&apos;-alert(1)-&apos;
Verify the technique worked by right-clicking, selecting "Copy URL", and pasting the URL in the browser. Clicking the name above your comment should trigger an alert.

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/f88ead52-a7dc-46f8-99fd-ee1e246607bb)

# Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped

This lab contains a [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search blog functionality. The reflection occurs inside a template string with angle brackets, single, and double quotes HTML encoded, and backticks escaped. To solve this lab, perform a cross-site scripting attack that calls the alert function inside the template string.

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/1c984b83-3f20-4b31-87f0-7b4362d3512a)

Replace your input with the following payload to execute JavaScript inside the template string: ${alert(1)}

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/3a5f76a7-73c2-454c-8314-f31f9bae0022)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/6d51b2c7-8393-4fdd-8f83-7f5596243bf7)

