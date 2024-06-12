<details>
<summary>

### Apprentice lab: [Basic SSRF against the local server](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost)

</summary>

***This lab has a stock check feature which fetches data from an internal system.<br>
    To solve the lab, change the stock check URL to access the admin interface 
    at<br>`http://localhost/admin` and delete the user `carlos`.***

- Solution

    1. Browse the site, and look for the *Check stock* functionality on a product.
    2. Intercept *Check stock*
    3. In the *Request* make the `stockApi` equal to `http://localhost` (URL encode it `⌘ U`) and foward.
    4. Notice we get an *Admin panel* in the *Response*. `/admin` endpoint has been exposed.
    5. Attempting to delete `carlos` reveals `/admin/delete?username=carlos`
    6. Intercept *Check stoke* and make `stockApi` equal to `http://localhost/admin/delete?username=carlos` delivering a SSRF attack.

</details>

