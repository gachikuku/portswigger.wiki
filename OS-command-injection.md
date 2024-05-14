## APPRENTICE

<details>
<summary>

### Lab: [OS command injection, simple case](https://portswigger.net/web-security/os-command-injection/lab-simple)

</summary>

***This lab contains an OS command injection vulnerability in the product stock checker.<br>
The application executes a shell command containing user-supplied product and store IDs, and returns the raw output from the command in its response.<br>
To solve the lab, execute the whoami command to determine the name of the current user.***

1. Burp Suite is used to intercept when pressing *Check stock*.

2. By [modifying](https://chat.openai.com/share/8135e2f9-f8c1-465f-adc6-3bc20fe30fe2) 
    the `POST` request as shown, we pass the lab.

    
<img width="1043" alt="Screenshot 2024-05-15 at 00 31 38" src="https://github.com/gachikuku/portswigger/assets/11743804/126576c4-398d-4307-86a0-0334b0c478fb">

</details>
