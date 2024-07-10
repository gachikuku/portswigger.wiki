<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-authentication-bypass):<br> Host header authentication bypass

</summary>

***This lab makes an assumption about the privilege level of the user based on the HTTP Host header.<br> To solve the lab, access the admin panel and delete the user `carlos`.***

- Solution

    1. Visit `/admin` endpoint.
    2. Intercept on (using `mitmproxy`) and reload page.
    3. Notice an HTTP/2 Request is made. Add `:authority` Header and set it to `localhost`.
    4. Do the same for delete poor `carlos` request.

> IMPORTANT NOTE:<br>
> See [discussion](https://github.com/mitmproxy/mitmproxy/discussions/7006) as on why `:authority` pseudo-header is used, instead of `Host`.

</details>


