## reflected

<details>
<summary>

### Apprentice lab: [Reflected XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)

</summary>

***This lab contains a simple [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected)
vulnerability in the search 
<br>functionality.
<br>To solve the lab, perform a cross-site scripting attack that calls the `alert` function.***

When clicking on *Search* we notice we have a `?search=` parameter.<br>
So by encapsulating `alert(1)` within script tags we pass the lab.

- Url encoded, has been the default in the browser.
    ```
    https://uuid.web-security-academy.net/?search=%3Cscript%3Ealert(1)%3C/script%3E
    ```

</details>

## stored

<details>
<summary>

### Apprentice lab: [Stored XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded)

</summary>

***This lab contains a [stored cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/stored)
vulnerability in the comment functionality.<br>
To solve this lab, submit a comment that calls the `alert` function when the blog post is<br>
viewed.***

- Simply make a comment
    ```html
    <script>alert(1)</script>
    ```

> NOTE:<br>
>   Stored XSS is in the database so it will not be immediately visible.<br>
>   So when viewing the blog post again `alert(1)` will be displayed.

</details>

