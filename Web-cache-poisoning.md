<details>
<summary>

### Practitioner [lab]():<br>

</summary>


- Solution 

    1. Get param-miner's wordlist
        ```
        curl 'https://raw.githubusercontent.com/PortSwigger/param-miner/refs/heads/master/resources/headers' > headers.txt
        ```
    2. Run ffuf to get the unkeyed header.
        ```
        ffuf -w headers.txt -u "https://0ad200fa04ccb50281a5348b008e008b.web-security-academy.net/?cb=FUZZ" -H "FUZZ: canary123" -mr "canary123"
        ```

</details>
