## password-based

<details>
<summary>

### APPRENTICE: [Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

</summary>

***This lab is vulnerable to username enumeration and password brute-force attacks. It has an account with a predictable username and password, which can be found in the following wordlists:***

- ***[Candidate usernames](https://portswigger.net/web-security/authentication/auth-lab-usernames)***
- ***[Candidate passwords](https://portswigger.net/web-security/authentication/auth-lab-passwords)***

***To solve the lab, enumerate a valid username, brute-force this user's password, then access their account page.***

- Solution

    1. Browse to the *login* page and sumbit an invalid username and password.

    2. Observe the page response and notice *"Invalid username"*.
    
    3. Find out the username.
        ```sh
        hydra -V -I -L usernames.txt -p *invalid* uuid.web-security-academy.net https-post-form "/login:username=^USER^&password=*invalid*:Invalid username" 
        ```

    4. Sumbit an invalid password, with the valid username.

    5. Observe the page response and notice *"Invalid password"*.

    6. Find out the password.
        ```sh
        hydra -V -I -l *valid* -P passwords.txt uuid.web-security-academy.net https-post-form "/login:username=*valid*&password=^PASS^:Incorrect password" 
        ```
    7. Boom

<br>

> Using `hydra` can be tricky to use. *View-source* `⌘ ⌥ U` when using `hydra`. <br>
> For example is the method *http* or *https*, is the type of the input *user* or *username*?

</details>

## multi-factor

<details>
<summary>

### Lab: [2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass) {APPRENTICE}

</summary>

***This lab's two-factor authentication can be bypassed. You have already obtained a valid username and password, but do not have access to the user's 2FA verification code. To solve the lab, access Carlos's account page.***

- ***Your credentials: `wiener:peter`***
- ***Victim's credentials `carlos:montoya`***

- Solution ([Explaination](https://portswigger.net/web-security/authentication/multi-factor#bypassing-two-factor-authentication))

    1. Log in as `wiener:peter`.
    2. Enter 2FA code, sent via email.
    3. Notice the url once logged in as `wiener:peter`. `https://uuid.web-security-academy.net/my-account?id=wiener`
    4. Log out, and log back in as `carlos:montoya`.
    5. When prompted for 2FA verification, paste the url as if already logged in. `https://uuid.web-security-academy.net/my-account?id=carlos`

</details>

<details>
<summary>

### Lab: [2FA broken logic](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic) *PRACTITIONER*

</summary>

******

</details>






<details>
<summary>
  <div style="display: flex; justify-content: space-between; align-items: center; width: 100%;">
    <span>### Lab: <a href="https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic">2FA broken logic</a></span>
    <span style="white-space: nowrap;">PRACTITIONER</span>
  </div>
</summary>

******

</details>

