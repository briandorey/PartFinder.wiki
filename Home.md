PartFinder is a Component inventory website running on asp.net and using a SQL Server Express database.

PartFinder is written in C# and runs on IIS servers on the Windows platform. The storage is using a SQL Server database, either full or express versions

This can also be run on a Windows desktop / laptop running Windows 10 Pro with the installation of the IIS services and SQL Server Express.
Installation

To install and setup PartFinder, download the files from Github https://github.com/briandorey/PartFinder and extract to a folder.

## Database setup
In SQL Manager, create a new database called PartFinder and run database.sql in partfinder/setup to create the database tables, views and add default data for footprints and part categories.

Create a new user for the database and give the following permissions: Connect, Select, Update, Delete, Execute.

Edit the web.config file in the PartFinder root and update the connection string MainConn in with the username and password for your database.

## IIS Setup

In Internet Information Services (IIS) Manager, create a new website and set the folder path to the location you extracted the files.
Setup Security

If you are running this application on a public facing connection or server, you need to create a login using an email address and password.

To add the first user, go to the /setup folder in your web browser and create your first user account to sign into Part Finder.

Delete the setup folder once setup is completed.

The system can be used on an intranet or local machine without the login requirement by commenting out the following section in the web.config file:

<authentication mode="Forms"> 
<forms name=".ASPXAUTH" loginUrl="/login.aspx" path="/" timeout="30" defaultUrl="/default.aspx" /> 
</authentication> <authorization> 
<deny users ="?" /> <allow users = "*" /> 
</authorization>  

## Images and File Manager Permissions

The admin section contains a file manager which allows you to create directories / folders and add files within the "/docs" folder in the website root.

This will need to add read/write permissions for the IIS/User account on your server/computer for this folder.