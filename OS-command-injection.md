## APPRENTICE

### - lab: OS command injection, [simple case](https://portswigger.net/web-security/os-command-injection/lab-simple)

***This lab contains an OS command injection vulnerability in the product stock checker.<br>
The application executes a shell command containing user-supplied product and store IDs, and returns the raw output from the command in its response.<br>
To solve the lab, execute the whoami command to determine the name of the current user.***

1. Burp Suite is used to intercept when pressing *Check stock*.

2. By modifying[^1] the `POST` request as shown in the image we pass the lab.


## References

[^1]: [ChatGPT ](https://chat.openai.com/share/8135e2f9-f8c1-465f-adc6-3bc20fe30fe2)
