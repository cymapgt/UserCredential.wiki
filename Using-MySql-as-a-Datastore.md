_**USING MYSQL AS A DATASTORE**_

To support the new UserCredential Service, you will need some additional tables. Below is the SQL to create these tables, which have been tested in MySQL and its variants.  

**usercredential_userstatetype**  

This table stores the states a user account can have in the system. The primary keys of the values in this table are symmetrical to the _USERCREDENTIAL_USERSATE_* named constants that come in the file _config/NamedConstant.php_ which is in the PHPUserCredential package. As such, it is imperative to run the INSERT SQL on the left as well.

**NB:** For additional security, you may give the database user under which the application runs only read only rights at table level for this particular table, as well as usercredential_passwordhistorytype table.

    `CREATE TABLE `usercredential_userstatetype` (`      
     ``id` int(11) unsigned NOT NULL AUTO_INCREMENT,`       
      ``description` varchar(255) NOT NULL,`        
     `PRIMARY KEY (`id`),`     
     `UNIQUE KEY `description_UNIQUE` (`description`)`     
    `) ENGINE=InnoDB DEFAULT CHARSET=latin1 ;`   
    `INSERT INTO usercredential_userstatetype VALUES (‘1’,’USERCREDENTIAL ACCOUNTSTATE LOGGEDOUT’);`
    `INSERT INTO usercredential_userstatetype VALUES (‘2’,’USERCREDENTIAL ACCOUNTSTATE LOGGEDIN’);`
    `INSERT INTO usercredential_userstatetype VALUES (‘3’,’USERCREDENTIAL ACCOUNTSTATE LOCKED1’);`
    `INSERT INTO usercredential_userstatetype VALUES (‘4’,’USERCREDENTIAL ACCOUNTSTATE LOCKED2’);`
    `INSERT INTO usercredential_userstatetype VALUES (‘5’,’USERCREDENTIAL ACCOUNTSTATE RESET’);`
    `INSERT INTO usercredential_userstatetype VALUES (‘6’,’USERCREDENTIAL ACCOUNTSTATE SUSPENDED’);`
    `INSERT INTO usercredential_userstatetype VALUES (‘7’,’USERCREDENTIAL ACCOUNTSTATE WEAKPASSWD’);`

**usercredential_passwordhistorytype**

This table stores values that represent the circumstance under which a user password may change. The two entries ADMIN RESET and USER CHANGE should be included by default, so you should run the INSERT queries as well

    ``CREATE TABLE `usercredential_passwordhistorytype` ('          `
     ```id` int(11) unsigned NOT NULL AUTO_INCREMENT,`          `
     ```description` varchar(255) NOT NULL,`           `
     ``PRIMARY KEY (`id`),`          `
     ``UNIQUE KEY `description_UNIQUE` (`description`)`          `
    ``) ENGINE=InnoDB DEFAULT CHARSET=latin1`       `
    ``INSERT INTO usercredential_passwordhistorytype VALUES(‘1’,’ADMIN RESET’);``
    ``INSERT INTO usercredential_passwordhistorytype VALUES(‘2’,’USER CHANGE’);``

**usercredential_passwordhistory**

Stores the historical password hashes against which password history changes are checked. It will need to be maintained, as may grow large over time. I shall discuss this in another post

    `CREATE TABLE `usercredential_passwordhistory` (`
      ``id` int(11) unsigned NOT NULL AUTO_INCREMENT,`
      ``user_id` int(10) unsigned NOT NULL,`
      ``history_type_id` int(11) unsigned NOT NULL,`
      ``password` varchar(60) NOT NULL,`
      ``timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,`
      `PRIMARY KEY (`id`),`
      `UNIQUE KEY `usercredentialpasswordhistory_UNIQUE_1` (`user_id`,`timestamp`),`
      `KEY `passwordhistorytype_passwordhistory_fk1_idx` (`history_type_id`),`
      `CONSTRAINT `passwordhistorytype_passwordhistory_fk1` FOREIGN KEY (`history_type_id`) 
    REFERENCES `usercredential_passwordhistorytype` (`id`) ON UPDATE CASCADE`
    `) ENGINE=InnoDB DEFAULT CHARSET=latin1 `

**usercredential_userstate**

Each change in state in a user table is recorded in this table. The user state table is the most frequently accessed by applications in terms of reads. It also is the table that grows fastest, so maintenance is required. We will cover that in another topic going forward.

    `CREATE TABLE `usercredential_userstate` (`
      ``id` int(11) unsigned NOT NULL AUTO_INCREMENT,`
      ``user_id` int(10) unsigned NOT NULL,`
      ``userstatetype_id` int(11) unsigned NOT NULL,`
      ``timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,`
      ``description` varchar(255) NOT NULL,`
      `PRIMARY KEY (`id`),`
      `UNIQUE KEY `usercredentialuserstate_UNIQUE_1` (`user_id`,`timestamp`,`userstatetype_id`),`
      `KEY `userstatetype_usercredential_fk1_idx` (`userstatetype_id`),	`
      `CONSTRAINT `userstatetype_usercredential_fk1` FOREIGN KEY (`userstatetype_id`)
    REFERENCES  `usercredential_userstatetype` (`id`) ON UPDATE CASCADE`
    `) ENGINE=InnoDB  DEFAULT CHARSET=latin1`

**user**

Your implementation usually comes with a user table. The ALTER script adds three columns that enable us plug in the account policies to support PHPUserCredential service. If you are not comfortable altering the default table, you may have this in a separate table and maintain a 1 - 1 relationship to the user table.

    `ALTER TABLE user`
    `ADD COLUMN  `lastpasswordchange` DATETIME NULL DEFAULT NULL,`
    `ADD COLUMN `failedlogincount` TINYINT(1) NULL DEFAULT NULL,`
    `ADD COLUMN `lastfailedlogin` DATETIME NULL DEFAULT NULL`


