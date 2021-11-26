## 1. How to apply database changes locally
Description: Currently, remote database is hosted on clever-cloud.com but it is necessary to localised the database on our machine for unit testing. Whenever there is a database update, our local should also be updated so that it is sync to the repo.

To apply on the local branch: 
1. Once you know that the api change associated to the database changed is already updated on the master/main do **git checkout main**, **git pull**
2. Open MySQL Workbench
3. Open Localhost connection
4. Go to Administration and Click '**Data Import/Restore**'
5. Go to **Import to Disk**
6. Choose **Import from Self-Contained File**
7. Import  _Excursion-Management/project/database/bdbarmr9bpoyjedn4yyi v5.sql_
8. Create new database by clicking "new". But if you do not want to create a new database, just choose a database to replaced to and proceed to the next step. However, creating a new database is recommended to preserve a backup and for tracing 
9. Make sure that the **dropdown** on the bottom part of the window before the **start import** button is set to **Dump Structure and Data**
10. **Click Start Import**
11. Go to _Excursion-Management/project/api/thu-excursion/src/main/resources/application.properties_
12. Modify **spring.datasource.url** by changing: 
      __jdbc:mysql://localhost:3306/(name of newly imported database here)?allowPublicKeyRetrieval=true&useSSL=false__
13. Modify **spring.datasource.username** (only if applicable)
14. Modify **spring.datasource.password** (only if applicable)
15. Save application.properties. 
16. Open the file :
_Excursion-Management/project/api/thu-excursion/src/main/java/com/thuexcursion/crud/SpringBootThuexcursionCrudApplication.java_
in any IDE
17. Run the program
18. Launch PostMan and test the endpoint