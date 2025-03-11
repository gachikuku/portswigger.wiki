<details>
<summary>

### Practitioner [lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-header):<br>Web cache poisoning with an unkeyed header

</summary>

- Solution 

    1. Get param-miner's wordlist<br>
        `curl -o headers.txt 'https://raw.githubusercontent.com/PortSwigger/param-miner/refs/heads/master/resources/headers`

    2. Run ffuf to get the unkeyed header.<br>
        `ffuf -w headers.txt -u "https://0ad200fa04ccb50281a5348b008e008b.web-security-academy.net/?cb=FUZZ" -H "FUZZ: canary123" -mr "canary123"`

</details>
