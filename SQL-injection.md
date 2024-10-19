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
