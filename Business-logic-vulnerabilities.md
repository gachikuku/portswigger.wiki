<details>
<summary>

### Apprentice [lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls):<br> Excessive trust in client-side controls

</summary>

***This lab doesn't adequately validate user input. You can exploit a logic flaw in its purchasing workflow to buy items for an unintended price. To solve the lab, buy a "Lightweight l33t leather jacket".<br>You can log in to your own account using the following credentials: `wiener:peter`***

- Solution

    1. Click on *View details* of the item.
    2. Intercept on and click on *Add to cart*.
    3. Modify *price* of the item, in the `POST` *request*.
    4. Go to *My account*, and log in as `wiener:peter`.
    5. Go to shop cart and click on *Place order*.
    
</details>
