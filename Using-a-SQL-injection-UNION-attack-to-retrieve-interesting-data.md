# Using a SQL injection UNION attack to retrieve interesting data

This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables. To construct such an attack, you need to combine some of the techniques you learned in previous labs.

![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/c77186ff-8d3d-44fc-8982-b98c77ab88bf)
The database contains a different table called users, with columns called username and password.perform a SQL injection UNION attack that retrieves all usernames and passwords, and use the information to log in as the administrator user.

![Screenshot 2024-04-24 201923](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/c382ecac-813e-4cc4-9c5d-88569658ffc3)

 payload to retrieve the contents of the users table:

'+UNION+SELECT+username,+password+FROM+users--
Verify that the application's response contains usernames and passwords.
![Screenshot 2024-04-24 202023](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/7e4a9a32-3406-4c99-9d9a-2bdcf2150c50)

