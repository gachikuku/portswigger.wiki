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

2. By modifying the `POST` request as shown below, we pass the lab.



</details>

