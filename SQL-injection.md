## APPRENTICE

### SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

#### Modify the category parameter, giving it the value

-
    ```sql
    'OR 1=1 --
    ```

Single quote **'** escapes the quotes and -- adds comments after anything else!

also running `sqlmap -u <URL> --batch` revealed that the DBMS was PostgreSQL.

## PRACTITIONER
