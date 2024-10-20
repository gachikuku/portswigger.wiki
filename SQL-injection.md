<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data):<br>SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

</summary>

This lab contains a [SQL injection](https://portswigger.net/web-security/sql-injection) vulnerability in the product category filter. When the user selects a category, the application carries out a SQL query like the following:<br>
```
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```
To solve the lab, perform a SQL injection attack that causes the application to display one or more unreleased products.

- Solution

    1. Select a *category*.
    2. Test by adding a `'` at the end. There is status code of 500 meaning internal error.
    3. Adding `--` at the end of the query, resolves the internal error and nothing is displayed.
    4. Imagine an SQL query and modify it by finally adding a truthy value too, to the following.
        ```
        ' OR 1=1 --
        ```

</details>

<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/sql-injection/lab-login-bypass):<br>SQL injection vulnerability allowing login bypass

</summary>

This lab contains a [SQL injection](https://portswigger.net/web-security/sql-injection) vulnerability in the login function.<br>
To solve the lab, perform a SQL injection attack that logs in to the application as the `administrator` user.

- Solution

    1. Try login at `wiener:peter`
    2. Try login as `administrator` but with the `'` appended. Notice the code 500 of internal error which hints an SQL query is taking place in server side.
    3. *Username* and *password* fields are combined to make an SQL query.
    4. Visual the query, add `administrator` in the username field and `' or 1=1 --` in the password field.

> NOTE:<br>
> `'` Closes the string so we are able to tinker the query.<br>
> `--` is added always in the end so we comment everything to the right side.<br>
> Truth value is added for the query logic. If something OR something that is always true like (1=1).

</details>

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns):<br>SQL injection UNION attack, determining the number of columns returned by the query

</summary>

This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables. The first step of such an attack is to determine the number of columns that are being returned by the query. You will then use this technique in subsequent labs to construct the full attack.<br>To solve the lab, determine the number of columns returned by the query by performing a [SQL injection UNION](https://portswigger.net/web-security/sql-injection/union-attacks) attack that returns an additional row containing null values.
    
- Solution

    1. Select a category.
    2. Adding a `'` causes an internal error.
    3. Use `order by 1` to find out the number of columns.
    4. Then use the number before the error to use for null.
        ``` 
        ' union select null, null, ..., null -- 
        ```

</details>

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text):<br>SQL injection UNION attack, finding a column containing text

</summary>

This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables. To construct such an attack, you first need to determine the number of columns returned by the query. You can do this using a technique you learned in a [previous lab](https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns). The next step is to identify a column that is compatible with string data.<br>
The lab will provide a random value that you need to make appear within the query results. To solve the lab, perform a [SQL injection UNION](https://portswigger.net/web-security/sql-injection/union-attacks) attack that returns an additional row containing the value provided. This technique helps you determine which columns are compatible with string data.

- Solution

    1. Try `order by` to find out the number of columns.
    2. After that use `union select null, null, null` replacing each with a data type of interest.

</details>

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables):<br>SQL injection UNION attack, retrieving data from other tables

</summary>

This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables. To construct such an attack, you need to combine some of the techniques you learned in previous labs.<br>
The database contains a different table called `users`, with columns called `username` and `password`.<br>
To solve the lab, perform a [SQL injection UNION](https://portswigger.net/web-security/sql-injection/union-attacks) attack that retrieves all usernames and passwords, and use the information to log in as the `administrator` user.

- Solution

    1. Select a category.
    2. Type `' union select username, password from users --`.
    3. Log in as administrator.

</details>
