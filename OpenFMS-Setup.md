## How to set up OpenFMS for my event?
To set up OpenFMS is rather easy but time consuming for the first time you run the program.

1. Download the release of OpenFMS from the Release page.
2. Install SQL Server 2017 and set up a local server called MY-PC.
3. Install SQL Management Studio and connect to the MY-PC server you created.
4. Create a new SQL database called OpenFMS.
5. Create a new tables called: teaminfo. The rows are configured like this:
| Name          | Value         |
| ------------- | ------------- |
| Id            | Int           |
| Wpa           | varchar(8)    |
| Name          | varchar(50)   |