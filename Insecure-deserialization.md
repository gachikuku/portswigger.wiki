<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-objects):<br>Modifying serialized objects

</summary>

- Solution

    1. Log in as `wiener:peter`.
    2. Check the cookie set from the website.
    3. URL decode it and then `base64 -d` decode it.
    4. Change the admin value from 0 to 1 (true).
    5. URL encode it and then `base64` encode it.
    6. Use the modified cookie, **R**fresh and access *Admin* panel to delete carlito.

</details>
