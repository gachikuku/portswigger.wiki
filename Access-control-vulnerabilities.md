## APPRENTICE

<details>
<summary>

### Lab: [Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)

</summary>

***This lab has an unprotected admin panel.<br>
Solve the lab by deleting the user `carlos`.***

- Solution

```
ffuf -u 'https://0afe00d1039a61c7833cdd5d00f300a6.web-security-academy.net/FUZZ' \
            -w Developer/wordlist/SecLists/Fuzzing/fuzz-Bo0oM.txt
```


</details>

