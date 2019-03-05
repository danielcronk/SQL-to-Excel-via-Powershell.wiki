Each of the following are set to their own variable. To see what I used, look at the code I posted. 
1. Define the server URL or IP.
2. Define the database name.

3. If the server requires a username and password:
Define username
Define password
Define an object for the connection. 
Open the connection: 
`$connection.ConnectionString = "Server = $SQLServer; Database = $DBName; uid = $usr; pwd = $pwd;"`
`$connection.open()` where all the variable names are the ones you previously created.

4. If the server does not require a password:
Define an object for the connection. 
Open the connection: 
`$connection.ConnectionString = "Server = $SQLServer; Database = $DBName; Integrated Security = True;"`
`$connection.open()` where all the variable names are the ones you previously created.