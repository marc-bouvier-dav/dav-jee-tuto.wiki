Ce tutorial permet de créer une connectionPool et une ressource JDBC dans Glasshfish Payara.
Il répond au prérequis du projet [005-persistence](https://github.com/marc-bouvier-dav/dav-jee-tuto/tree/master/005-persistence).
La ressource JNDI crée est la suivante : 
 - Nom jndi : jdbc/davidson-005
 - Nom de la base de données : davidson_005

Ce tutorial pourra être adapté pour créer d'autres sources de données.

***Disclaimer : La configuration de ces sources de données est sommaire et ne prend pas en compte des problématiques du monde réel (sécurité, sacalabilité). Ne pas utiliser en environnement de production tel quel.***


- Dans Netbeans, ouvrir l'onglet Services
![Services](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/001-service.PNG)

- Créer une base de données JavaDb (Derby) : Databases > JavaDb > Create database
![Create database](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/002-create-database.PNG)

- choisir un nom pour la base de données pas de mot de passe (par exemple davidson_005)
![](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/003-create-database-davidson.PNG)

- La base de données doit apparaître
![Base de données créée](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/004-database-davidson-created.PNG)

- Servers > GlassFish Server > Start
![Start Glassfish](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/005-start-glassfish-payara.PNG)

- Servers > Glassfish Server > View domain admin console
![View admin](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/006-view-admin.PNG)

- L'interface d'administration de Glassfish/Payara doit s'ouvrir (http://localhost:4848)
- JDBC > Connection Pools
![Glassfish / Payara admin](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/006-JDBC.PNG)

- new 
![Glassfish / Payara admin](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/007-connection-pools.PNG)

- Choisir un nom (ex. Davidson-005-persistence-pool)
- Ressource type : javax.sql.DataSource
- Database Driver Vendor : Derby
- next
![](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/008-davidson-005-persistence-pool.PNG)

- Additional properties : 
- User : davidson_005
- DatabaseName : davidson_005
- DataSourceName : davidson_005
- ServerName : localhost
- CreateDatabase : true
- PortNumber : 1527
- Password : davidson_005
- finish
![](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/009-addistional-properties.PNG)

- JDBC > Resources > new
![](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/010-JDBC.PNG)

- JNDI name : jdbc/davidson-005
- Pool name : Davidson-005-persistence-pool
- finish
![](https://raw.githubusercontent.com/marc-bouvier-dav/dav-jee-tuto/master/005-persistence/tuto-datasource-connection-pool/011-datasource-jdbc.PNG)