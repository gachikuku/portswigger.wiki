<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-authentication-bypass):<br> Host header authentication bypass
</summary>

This lab makes an assumption about the privilege level of the user based on the HTTP Host header.<br> To solve the lab, access the admin panel and delete the user `carlos`.

- Solution

    1. Visit `/admin` endpoint.
    2. Intercept on (using `mitmproxy`) and reload page.
    3. Notice an HTTP/2 Request is made. Add `:authority` Header and set it to `localhost`.
    4. Do the same for delete poor `carlos` request.

> IMPORTANT NOTE:<br>
> See [discussion](https://github.com/mitmproxy/mitmproxy/discussions/7006) as on why `:authority` pseudo-header is used, instead of `Host`.

</details>

<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning/lab-host-header-basic-password-reset-poisoning):<br>Basic password reset poisoning

</summary>

This lab is vulnerable to password reset poisoning. The user `carlos` will carelessly click on any links in emails that he receives. To solve the lab, log in to Carlos's account.<br>
You can log in to your own account using the following credentials: `wiener:peter`. Any emails sent to this account can be read via the email client on the exploit server. 

- Solution

    1. Login as `wiener:peter`.
    2. Do what normally would someone do, if password was lost. Study the flow.
    3. Modify the POST request of `/forgot-password` by adding a [`:authority: domain`](https://stackoverflow.com/questions/70502726/what-is-the-purpose-of-http2-pseudo-headers-authority-method) header and changing the username to `carlos`.
    4. Replay (**`r`**) the request and go to logs. A token is received from a different IP. Copy the token and reset the password for `carlos`.
    5. Login as `carlos`.

</details>

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-routing-based-ssrf):<br>Routing-based SSRF (Pro)

</summary>

******

</details>

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing):<br>SSRF via flawed request parsing (Pro)

</summary>

******

</details>
