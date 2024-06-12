<details>
<summary>

### Apprentice lab: [Source code disclosure via backup files](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files)

</summary>

***This lab leaks its source code via backup files in a hidden directory. To solve the lab, identify and submit the database password, which is hard-coded in the leaked source code.***

- Solution

    1. Check `/robots.txt`.
    2. Check `/backup`.
    3. Look through the source code for anything interisting.

</details>
