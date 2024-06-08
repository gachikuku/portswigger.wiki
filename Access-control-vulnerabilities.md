## APPRENTICE

<details>
<summary>

### Lab: [Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)

</summary>

***This lab has an unprotected admin panel.<br>
Solve the lab by deleting the user `carlos`.***

- Solution

    ```
    ffuf -u 'https://<uuid>.web-security-academy.net/FUZZ' \
         -w wordlist/SecLists/Fuzzing/fuzz-Bo0oM.txt

    ...

    robots.txt              [Status: 200, Size: 45, Words: 3, Lines: 3, Duration: 72ms]
    ```

    Looking at the `/robots.txt` endpoint we get `Disallow: /administrator-panel`.<br>
    After accessing the admin panel we are able to delete poor carlos.


</details>

<details>
<summary>

### Lab: [Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)

</summary>

***This lab has an unprotected admin panel. It's located at an unpredictable location, but the location is disclosed somewhere in the application.<br>
Solve the lab by accessing the admin panel, and using it to delete the user `carlos`.***

- Solution 

    Checking source `view-source:https://<uuid>.web-security-academy.net/`.<br>
    We get an interisting endpoint `/admin-7eqvdh` and poor carlos gets deleted.

</details>
