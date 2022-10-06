# Databases in AWS

this week was about the types of databases that AWS offers to it's clients. The two we worked with were Relational Database Services (RDS) and DynamoDB.

## RDS

RDS is a SQL-like database that can be used like every other database that operates on SQL. AWS uses RDS with subnet groups to allow people from different AZ's to access the database and manipulate data in it. We created a subnet group that had SQL access from both the us-east-1a zone, and the east-1b zone. Once that security/subnet group was created, we attached it to the RDS and then accessed the database via the public address that AWS assigns it. 

## DynamoDB

DBD is a NoSQL (not only SQL) database that allows users to create items for the DB, and they don't have to follow a specific naming culture. The Attribute Titles can be different between the items that are uploaded to the table, but as long as they have the same core attribute, they can be stored in the same table. 

Here's an example of my Music table that has an album from the Melodic Metalcore band Dayseeker, as well as an example song from Adam.

![image](https://user-images.githubusercontent.com/70776282/194415548-0e03c9cb-10fd-4e1d-807f-9f6ae4ad10a7.png)
