Solarized dark             |  Solarized Ocean
:-------------------------:|:-------------------------:
![](https://github.com/altercation/solarized/raw/master/img/solarized-fontsamples-light.png)  |  ![](https://github.com/altercation/solarized/raw/master/img/solarized-fontsamples-dark.png)

## APPRENTICE

<details>
<summary>

### Lab: [Exploiting XXE using external entities to retrieve files](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files)

</summary>

***This lab has a "Check stock" feature that parses XML input and returns any unexpected<br>values in the response.<br>
    To solve the lab, inject an XML external entity ([XXE](https://portswigger.net/web-security/xxe)) 
    to retrieve the contents of the `/etc/passwd` file.***

1. Burp Suite is used to intercept when pressing *Check stock*.

2. By [modifying](https://chat.openai.com/share/8135e2f9-f8c1-465f-adc6-3bc20fe30fe2) 
    the `POST` request as shown, we pass the lab.

        
<img width="1043" alt="Screenshot 2024-05-15 at 00 31 38" src="https://github.com/gachikuku/portswigger/assets/11743804/126576c4-398d-4307-86a0-0334b0c478fb">

</details>

