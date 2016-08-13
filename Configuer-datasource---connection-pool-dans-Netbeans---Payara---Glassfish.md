
 - Dans Netbeans, ouvrir l'onglet Services
![Services](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/001-service.PNG)
 - Créer une base de données JavaDb (Derby) : Databases > JavaDb > Create database
![Create database](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/002-create-database.PNG)
 - choisir un nom pour la base de données (par exemple davidson_005
![](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/003-create-database-davidson.PNG)
 - La base de données doit apparaître
![Base de données créée](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/004-database-davidson-created.PNG)
 - Servers > GlassFish Server > Start
![Start Glassfish](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/005-start-glassfish-payara.PNG)
- Servers > Glassfish Server > View domain admin console
![View admin](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/006-view-admin.PNG)
- L'interface d'administration de Glassfish/Payara doit s'ouvrir (http://localhost:4848)
![View admin](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/006-JDBC.PNG)
![Glassfish / Payara admin](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/007-connection-pools.PNG)
![](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/008-davidson-005-persistence-pool.PNG)
![](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/009-addistional-properties.PNG)
![](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/010-jdbc-resources.PNG)
![](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/011-datasource-jdbc.PNG)