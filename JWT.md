<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature):<br>JWT authentication bypass via unverified signature

</summary>

This lab uses a JWT-based mechanism for handling sessions. Due to implementation flaws, the server doesn't verify the signature of any JWTs that it receives.<br>
To solve the lab, modify your session token to gain access to the admin panel at `/admin`, then delete the user `carlos`.<br>
You can log in to your own account using the following credentials: `wiener:peter`


- Solution

</details>

> [!CAUTION]
> *[JWT uses Base64url, which is slightly different from Base64.](https://stackoverflow.com/questions/58341833/why-base64-is-used-in-jwts#answer-58344036)*<br>
> *Differences*
> | Base64  | Base64url |
> | :-----: | :-------: |
> |      +  |        -  |
> |      /  |        _  |
> |      =  |           |
