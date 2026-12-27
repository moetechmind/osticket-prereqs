# Installing osTicket on an Azure virtual machine

I installed osTicket, an open-source help desk ticketing system, on a Windows 10 virtual machine in Azure. All screenshots are from my own lab.

I completed this lab as part of my IT training with CourseCareers. It's the first of three osTicket labs:

1. **Installation** (this page)
2. [Configuration](https://github.com/moetechmind/post-install-config)
3. [Ticket lifecycle](https://github.com/moetechmind/ticket-lifecycle)

<img src="https://i.imgur.com/7tPDc14.png" width="700" alt="osTicket staff login page for Mohammed's Help Desk">

## What I used

| Software | Purpose |
| --- | --- |
| Azure virtual machine, Windows 10 | Hosts the help desk |
| IIS with CGI | Web server |
| PHP 7.3.8, PHP Manager, URL Rewrite Module | Runs osTicket's PHP code in IIS |
| Visual C++ Redistributable | Required by PHP |
| MySQL 5.5 | Stores tickets, users and settings |
| HeidiSQL | Creates and manages the database |
| osTicket 1.15.8 | Ticketing system |

## 1. Create the virtual machine

I created a resource group and a Windows 10 virtual machine, then connected to it with Remote Desktop.

<img src="https://i.imgur.com/emrcmPK.png" width="700" alt="Azure settings for the osticket-vm virtual machine">

## 2. Turn on IIS

In **Turn Windows features on or off**, I enabled Internet Information Services and the CGI feature. IIS needs CGI to run PHP.

<img src="https://i.imgur.com/T7djEHb.png" width="700" alt="CGI selected in Windows Features">

## 3. Install PHP and MySQL

- Installed PHP Manager and the URL Rewrite Module for IIS.
- Created `C:\PHP` and extracted the PHP files into it.
- Installed the Visual C++ Redistributable.
- Installed MySQL and set a password for the database.

<img src="https://i.imgur.com/2Ugthb9.png" width="700" alt="PHP files extracted to C:\PHP">

<img src="https://i.imgur.com/84IOQHR.png" width="500" alt="MySQL Server 5.5 setup completed">

## 4. Add osTicket to IIS

- Copied osTicket's `upload` folder into `C:\inetpub\wwwroot` and renamed it `osTicket`.
- Restarted IIS and opened the osTicket site.

<img src="https://i.imgur.com/3y16Qn9.png" width="700" alt="osTicket site in IIS Manager">

## 5. Enable the PHP extensions

The setup page lists the PHP extensions that osTicket needs. I enabled the missing IMAP and Intl extensions in PHP Manager, then refreshed the page to check them.

<img src="https://i.imgur.com/BUT43Ra.png" width="700" alt="osTicket installer showing the PHP checks">

## 6. Prepare the configuration file

- Renamed `include\ost-sampleconfig.php` to `ost-config.php`.
- Gave the file open permissions temporarily, so the installer could write to it.

<img src="https://i.imgur.com/n1A5m6L.png" width="700" alt="Temporary permissions for ost-config.php">

## 7. Create the database and finish the installation

- Connected to MySQL with HeidiSQL and created a database called `osTicket`.
- Entered the help desk and database details in the installer, then ran it.

<img src="https://i.imgur.com/2DVcU3A.png" width="700" alt="Creating the osTicket database in HeidiSQL">

<img src="https://i.imgur.com/w95r2sg.png" width="700" alt="osTicket installation completed">

## 8. Secure the installation

- Deleted the `setup` folder, so nobody could run the installer again.
- Changed `ost-config.php` back to read-only.

## Skills practiced

- Setting up a web application on IIS
- Installing software in the right order and checking its requirements
- Creating a MySQL database
- Changing Windows file permissions
