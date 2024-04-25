This lab demonstrates a stored DOM vulnerability in the blog comment functionality. To solve this lab, exploit this vulnerability to call the alert() function.


Post a comment containing the following vector:

<><img src=1 onerror=alert(1)>
In an attempt to prevent XSS, the website uses the JavaScript replace() function to encode angle brackets. However, when the first argument is a string, the function only replaces the first occurrence. We exploit this vulnerability by simply including an extra set of angle brackets at the beginning of the comment. These angle brackets will be encoded, but any subsequent angle brackets will be unaffected, enabling us to effectively bypass the filter and inject HTML.

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/2e3635b2-d9d2-411e-bc58-97d2e44f2425)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/bb371e68-7729-4bcb-92f9-6df35bbe1f94)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/9dbebb50-8960-476a-b032-1ae44c46c27b)

