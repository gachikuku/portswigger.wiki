## APPRENTICE

<details>
<summary>

### Lab: [Exploiting XXE using external entities to retrieve files](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files)

</summary>

***This lab has a "Check stock" feature that parses XML input and returns any unexpected<br>values in the response.<br>
    To solve the lab, inject an XML external entity ([XXE](https://portswigger.net/web-security/xxe)) 
    to retrieve the contents of the `/etc/passwd` file.***

1. Burp Suite is used to intercept when pressing *Check stock*.

2. By modifying the `POST` request as shown below, we pass the lab.
    Initial POST request             |  Modified POST request
    :-------------------------:|:-------------------------:
    <img width="346" alt="Screenshot 2024-05-15 at 17 07 46" src="https://github.com/gachikuku/portswigger/assets/11743804/3a030697-65f9-442c-9474-da34d734ef23">  | <img width="532" alt="Screenshot 2024-05-15 at 17 08 36" src="https://github.com/gachikuku/portswigger/assets/11743804/953cacef-2d13-42ae-bde0-9663ecfd904a">

3.
    - Response
    <img width="1005" alt="Screenshot 2024-05-15 at 17 10 58" src="https://github.com/gachikuku/portswigger/assets/11743804/3e16bfe8-1681-4038-9348-6c9f2087fca0">

</details>

## blind

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction):<br>Blind XXE with out-of-band interaction (Pro)

</summary>

******

</details>

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction-using-parameter-entities):<br>Blind XXE with out-of-band interaction via XML parameter entities (Pro)

</summary>

******

</details>

<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-exfiltration):<br>Exploiting blind XXE to exfiltrate data using a malicious external DTD (Pro)

</summary>

******

</details>
