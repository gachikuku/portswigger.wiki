<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature):<br> JWT authentication bypass via unverified signature

</summary>

***This lab uses a JWT-based mechanism for handling sessions. Due to implementation flaws, the server doesn't verify the signature of any JWTs that it receives.<br>To solve the lab, modify your session token to gain access to the admin panel at `/admin`, then delete the user `carlos`.<br>You can log in to your own account using the following credentials: `wiener:peter`***

- Solution

    1. Log in as `wiener:peter`.
    2. Visit `/admin`.
    3. Notice the *JWT* generated, stored in the cookie. 
    4. Paste the token to `jwt.io`.

</details>
