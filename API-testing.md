<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation):<br>Exploiting an API endpoint using documentation

</summary>

To solve the lab, find the exposed API documentation and delete `carlos`. You can log in to your own account using the following credentials: `wiener:peter`.

- Solution

    1. Login as `wiener:peter`.
    2. Recon, find out an endpoint for an api. It's `/api`
    3. Read it's documentation.
    4. Do `e5` to change the verb to `DELETE` (`flow.set @focus method VERB`) and send that request to `/api/user/calors` endpoint.

</details>

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint):<br>Finding and exploiting an unused API endpoint

</summary>

To solve the lab, exploit a hidden API endpoint to buy a **Lightweight l33t Leather Jacket.** You can log in to your own account using the following credentials: `wiener:peter`.

</details>
