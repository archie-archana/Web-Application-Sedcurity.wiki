![image](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/9f93b942-9361-46e8-a4d5-bb6f3cd99ee2)

This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response so you can use a UNION attack to retrieve data from other tables.

The database contains a different table called users, with columns called username and password.

To solve the lab, perform a SQL injection UNION attack that retrieves all usernames and passwords, and use the information to log in as the administrator user.

Determine the number of columns that are being returned by the query and which columns contain text data. Verify that the query is returning two columns, only one of which contain text, using a payload like the following in the category parameter:

'+UNION+SELECT+NULL,'abc'--
![Screenshot 2024-04-24 204100](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/6221fac4-a0e5-4c6b-a55e-d114c309eb4b)

Use the following payload to retrieve the contents of the users table:

'+UNION+SELECT+NULL,username||'~'||password+FROM+users--
Verify that the application's response contains usernames and passwords.
![Screenshot 2024-04-24 204128](https://github.com/archie-archana/Web-Application-Sedcurity/assets/140914702/2019fc33-5138-4a20-907a-08f779be8780)


