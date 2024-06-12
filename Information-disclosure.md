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

<details>
<summary>

### Apprentice lab: [Information disclosure in error messages](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages)

</summary>

***This lab's verbose error messages reveal that it is using a vulnerable version of a third-party framework. To solve the lab, obtain and submit the version number of this framework.***

- Solution

    1. Check a *product*.
    2. Observe the endpoint with `productId` parameter expecting an integer. Try different types, perhaps a `char`.
    3. Observe the error messege.

</details>

<details>
<summary>

### Apprentice lab: [Information disclosure on debug page](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page)

</summary>

***This lab contains a debug page that discloses sensitive information about the application. To solve the lab, obtain and submit the `SECRET_KEY` environment variable.***

- Solution

    1. View-source. Notice in the commends there is an interisting endpoint.
    2. Search and find (`⌘ F`) for `SECRET_KEY`.

</details>
