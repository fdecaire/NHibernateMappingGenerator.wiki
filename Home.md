# Purpose

The purpose of this package is to generate the mapping objects needed in a C# project for Fluent NHibernate ORM usage.  In addition to this capability, there are additional features that allow the use of SQLLocalDB for unit testing.  

# How to Use this Program
* Download the Zipped file version of this program and compile with Visual Studio 2012 or better.
* When you run the program you'll see a window that will ask you to choose an MS SQL server instance.
* After choosing an instance from the drop-down, you'll see a list of databases in the chosen SQL Server.
* Check each database you want to scan to generate your ORM mappings.
* Click on the Generate button.  When this button becomes disabled, you're done.

# What is Generated

First, the ORM mappings used by Fluent NHibernate are generated.  Each table will be represented by one cs file in a directory named "Tables".  Stored procedures are copied and placed into cs files in a folder named StoredProcedures.  Views are copied into the Views directory and finally, constraints are copied into one cs file in the Constraints directory.  The stored procedure, view and constraint code is used by the unit testing helpers classes.  


# Unit Test Helpers

The source code contains a unit test project with sample unit tests.  The unit test helpers contain SQLLocalDB unit test objects that will setup a test instance, truncate test data and tear-down the test instance.  **If you use these helpers, you'll need to ensure that you use the assembly test flag to determine which database to access inside your code (called IsInUnitTest).  This flag will detect if your code is being run by a unit test project and you need to connect to the test instance and not your production data!**  Make sure you understand this danger before you attempt this.

# How to Use the Unit Test Helpers

You will need to create an "AssemblyCommon.cs" file inside your unit test project.  This code is executed when the assembly starts and ends.  It must call the UnitTestHelpers.Start() and .End() methods in order to setup and tear-down the SQLLocalDB.  You'll also need to download MS SQLLocalDB and install this on your machine used to test (it's free and it's tiny).  You can download SQLLocalDB here:

[SQLLocalDB (64 bit version)](http://download.microsoft.com/download/8/D/D/8DD7BDBA-CEF7-4D8E-8C16-D9F69527F909/ENU/x64/SqlLocalDB.MSI)

[SQLLocalDB (32 bit version)](http://download.microsoft.com/download/8/D/D/8DD7BDBA-CEF7-4D8E-8C16-D9F69527F909/ENU/x86/SqlLocaLDB.MSI)

You can copy the code from the AssemblyCommon.cs file that is located in the sample unit tests of this project.  Change your instance name and database name to match what you intend to test.  Currently Fluent NHibernate is necessary in order to generate the tables in the local instance, so you'll need to at least use NHibernate inside your unit tests to generate the tables (and then you can ignore NHibernate).  You can get Fluent NHibernate from NuGet, or just copy the DLLs from this sample source.

Next, you'll need to ensure that you cleanup your data every time you run a unit test.  So you'll need a test cleanup method:

```C#
[TestCleanup]
public void Cleanup()
{
	UnitTestHelpers.TruncateData();
}
```


# Pre-Loading Bulk Test Data

You can use the ReadData() method provided in the helpers to read an xml file containing data that you want to insert into SQLLocalDB.  First, you need to create an XML file with the default startup tags:

```XML
<?xml version="1.0" encoding="utf-8" ?>
<data>
	<database name="sampledata">
        <!-- your tables here -->
	</database>
</data>
```
Make sure this XML file is set to a Build Action of "Embedded".  Then you can scrape actual data from SQL Server using this syntax:

```SQL
SELECT * FROM product FOR XML RAW ('product'), ROOT('data'), ELEMENTS
```

or

```SQL
SELECT * FROM product FOR XML RAW ('product')
```
Then click on the link in SQL Server Management Studio and copy the XML code.  Paste this into the "your tables here" part of the xml above.

Now you can use the UnitTestHelpers.ReadData() method as demonstrated in the sample unit tests project.  If your xml code includes a primary key that is set up for auto increment, then the unit test will override this and insert the primary key that is in your xml data.  If you don't include the primary key in your XML, then the next key will be used when the data is insert into your test instance.

Your field data can be in elements like this:
```XML
<store>
	<name>Test Store</name>
	<address>123 Main St</address>
	<city>Baltimore</city>
	<state>MD</state>
	<zip>12345</zip>
</store>
```
Or in attributes like this:
```XML
<store Name="Test Store" Address="123 Main St" City="Baltimore" State="MD" Zip="12345" />
```

# Unit Testing a Stored Procedure

When you generate code to create stored procedures, there will be an object for each stored procedure inside the data layer project.  The stored procedure object will contain an instance that has a create method.  Use the following syntax to create the stored procedure in your test database:

```C#
ExampleStoredProcedure.Instance.CreateStoredProcedure();
```

This code should be contained in the [AssemblyInitialize] method inside the AssemblyCommon.cs source file.  That will cause the stored procedure to be created when the database and tables are created.  After the stored procedure is created, it can be used by any of your methods under test exactly as it is used in your real database.


# More Information

I'll be updating this description more in the future, but you can get more information from my blog: frankdecaire.blogspot.com.

Helpful Blog Articles:

https://blog.frankdecaire.com/2015/03/22/unit-testing-methods-that-call-stored-procedures/<br/>
https://blog.frankdecaire.com/2014/12/06/nhibernate-mapping-utility-update/<br/>
https://blog.frankdecaire.com/2014/11/30/entity-framework-unit-testing-with-sqllocaldb/<br/>
https://blog.frankdecaire.com/2014/10/04/fluent-nhibernate-mapping-generator/<br/>
https://blog.frankdecaire.com/2014/08/09/unit-testing-with-stored-procedures/<br/>
https://blog.frankdecaire.com/2014/07/26/unit-testing-dependencies/<br/>
https://blog.frankdecaire.com/2014/06/21/sqllocaldb-fast-unit-tests/<br/>

