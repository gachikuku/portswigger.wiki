<details>
<summary>

### Apprentice lab:<br> [OS command injection, simple case](https://portswigger.net/web-security/os-command-injection/lab-simple)

</summary>

***This lab contains an OS command injection vulnerability in the product stock checker.<br>
The application executes a shell command containing user-supplied product and store IDs, and returns the raw output from the command in its response.<br>
To solve the lab, execute the whoami command to determine the name of the current user.***

- Solution

    1. `mitmproxy` is used to intercept when pressing *Check stock*.
    2. Modify the `POST` request in the parameters by adding `&whoami`. The lab is completed.

> NOTE:<br>
> Simply setting the parameter to the command does not work.

</details>

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band):<br>Blind OS command injection with out-of-band interaction (Pro)

</summary>

******

</details>

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band-data-exfiltration):<br>Blind OS command injection with out-of-band data exfiltration (Pro)

</summary>

******

</details>
