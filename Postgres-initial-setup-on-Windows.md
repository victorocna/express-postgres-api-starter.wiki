## What is PostgreSQL?

Open source object-relational databse.

***

## Installations

There are three components that you will need in order to manage and visualize PostgreSQL data.

1. **PostgreSQL** in itself (*https://www.enterprisedb.com/downloads/postgres-postgresql-downloads*)

    At some point during the installation, you will pe prompted with this window. 
    
    ![alt text](./images/installations-postgresql-1.png "Title")

    As the helper suggests, **pgAdmin** presents a more visual way of managing PostgreSQL databases and servers. This component can also be installed sepparately, with the same result.

    Also note the fact that you will not need **Stack Builder**, so just uncheck the option.

    Make sure to remember the password you set during your installation, it will come in handy later :smiley:.

2.  **pgAdmin** (https://www.pgadmin.org/download/pgadmin-4-windows/)

    If you followed the steps presented in the previous section, you already have **pgAdmin** installed, so you can just skip this section :tada:.

    After choosing the right option for your Windows version (as guided by the text above the option list), you will be redirected to the coresponding download page. 

    ![alt text](./images/installations-pgadmin-1.png "Title")
    
    Here you will need to click on the *.exe* link, which downloads the **pgAdmin** installer. Open, Next, Finish :+1:.

3. **TablePlus** (https://tableplus.com/blog/2018/09/getting-started-with-tableplus-windows.html)

    This application is used for visualizing the data by connecting to a database. This connection can be done either via a *connection string*, or manually, by entering the necessary credentials (Host, Username, Password, Database).

    For TablePlus to work, you will also need to install **.NET Framework 4.7.2** (https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net472-web-installer) :exclamation:

    After installing **.NET Framework 4.7.2**, you can proceed to https://tableplus.com/windows and download the **TablePlus** installer. Open, Next, Finish :+1:.

***

## Usage

Firstly, let's create a database :tada:

By opening the **pgAdmin** application, you will be asked to provide the password set in the *Installations* section, twice:

1. after opening the **pgAdmin** application;
2. after accessing the *Servers* node in the *Browser* tab.

Once the second password is provided, the server tree should look like this

![alt text](./images/usage-1.png "Title")

Create a new database by right-clicking the *Databases* node, selecting [*Create* :arrow_right: *Database...*], and providing the database name. I named my new database *wiki_demo* :+1:.

![alt text](./images/usage-2.png "Title")

After creating the database via **pgAdmin**, open **TablePlus** and select [*Create a new connection...* :arrow_right: *PostgreSQL...*].

![alt text](./images/usage-3.png "Title")

Fill in the required fields (Host, Port, User, Password, Database), as well as the connection name. The default port is *5432*, which you can see by checking out the *Properties* panel, after selecting the desired server in **pgAdmin**.

Once the *PostgreSQL* form is submitted, you are already connected to your database!

Try adding a table to your database by opening **pgAdmin** and selecting [*Servers* :arrow_right: *Databases* :arrow_right: *your_database_name* :arrow_right: *Schemas* :arrow_right: *public* :arrow_right: *Tables* :arrow_right: *Create* :arrow_right: *Table...*]. Once you filled in the table name (for me it was *todos*), you can go see it in **TablePlus**.

![alt text](./images/usage-4.png "Title")

With these tools you will be able to manage and visualize local or remote PostgreSQL databases as you like! :tada:
