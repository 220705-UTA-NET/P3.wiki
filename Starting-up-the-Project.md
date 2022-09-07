# Dockerfile Locations

## Development Docker Repo

* ASP.NET API Server: docker pull beitzjr/p3_server
* Angular Front-End Server: docker pull beitzjr/p3_client
* Database Creation and Maintenance SQL: 'CREATE_SCHEMA_Project3_Dev_Database.sql'


## Production Docker Repo
* ASP.NET API Server: docker pull jdelacruz087/p3_server
* Angular Front-End Server: docker pull jdelacruz087/p3_client

## Additional Notes

* ASP.NET Servers look for an Environment Variable named MYSQLCONNSTR_CONN, if deploying to Azure Web App, set connection string to MYSQL named CONN.
* Database Creation and Maintenance SQL file located in root file of Repo. Name is: 'Project3_Dev_Database.sql'
