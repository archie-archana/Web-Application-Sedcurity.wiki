This lab demonstrates a reflected DOM vulnerability. Reflected DOM vulnerabilities occur when the server-side application processes data from a request and echoes the data in the response. A script on the page then processes the reflected data in an unsafe way, ultimately writing it to a dangerous sink.

To solve this lab, create an injection that calls the alert() function.
a alphanumeric value is searched

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/cbf0c44b-e008-40be-a64e-e72735ffcad6)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/e4de875a-b29f-41f3-aa25-9b2942d0fa8a)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/aef4965a-6ad2-4c26-acf5-0e46ff943d8f)
On the Intercept tab, notice that the string is reflected in a JSON response called search-results.
From the Site Map, open the searchResults.js file and notice that the JSON response is used with an eval() function call.
By experimenting with different search strings, you can identify that the JSON response is escaping quotation marks. However, backslash is not being escaped.
To solve this lab, enter the following search term:

\"-alert(1)}//


![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/87ef1be8-9b16-42cb-b8b8-3e7096457ad9)

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/9920358b-239c-4b3d-8267-04d991dc18c9)

