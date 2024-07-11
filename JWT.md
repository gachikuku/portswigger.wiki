<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature):<br> JWT authentication bypass via unverified signature

</summary>

***This lab uses a JWT-based mechanism for handling sessions. Due to implementation flaws, the server doesn't verify the signature of any JWTs that it receives.<br>To solve the lab, modify your session token to gain access to the admin panel at `/admin`, then delete the user `carlos`.<br>You can log in to your own account using the following credentials: `wiener:peter`***

- Solution

    1. Log in as `wiener:peter`.
    2. Visit `/admin`.
    3. Notice the cookie that has been generated is a JWT.
    4. Craft a JWT at [jwt.io](https://jwt.io), naming the `sub` as `administrator`.
        | from | to                |
        | ---- | ----              |
        | ```  | ```               |
        |   {                        {
        |     "alg": "HS256",          "alg": "HS256",
        |     "typ": "JWT"             "typ": "JWT" 
        |   }                        }
        |   {                        {
        |     "sub": "1234567890",    "sub": "administrator",     
        |     "name": "John Doe",     "name": "John Doe",   
        |     "iat": 1516239022       "iat": 1516239022   
        |   }                        }             
        |                                     
        | ```  | ```               |
    5. Set the generated JWT as the cookie for the rest of the *requests*.
    6. Delete poor `carlos`.

</details>
