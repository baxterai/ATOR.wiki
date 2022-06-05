 Dependencies Introduction
=================================

The source for OpenATOR is written in ISO C++, some of which may require ISO/IEC 14882:2011 (C++11).

OpenATOR requires the following software listed below to be pre-installed.


OpenATOR Execution Dependencies Installation
=================================

Install External Package 1 - Heitger Feature Detection (FD)
--------------------------------------
{FD v0.5b/c executable (Eg Linux: FD.exe, Windows: FD.exe)
	"heitger feature detection with RBB Endian Mod v0.5b" is
	olof Henricsson 96-06-07 release of Friedrich Heitger's SE binary with
		a) ras format endian swap, 
		b) ras format relaxed,
		c) multiple endian outputs for Keypoints exe, 
		d) Windows VS compatibility,
		e) change of binary name from SE to FD.exe};

	(Linux Ubuntu 14.04/16.04 Only)
	copy (Linux Ubuntu x86_64 compiled) FD.exe to ATOR.exe working folder

	(Linux EL5/6/7 Only)
	copy (Linux EL5 x86_64 compiled) FD.exe to ATOR.exe working folder

	(Windows XP/7/8/10 Only)
	copy (Windows XP/7/8/10 i386 compiled) FD.exe to ATOR.exe working folder
 
This version of Heitger FD may be downloaded via;

* (Linux) http://www.baxterai.com/utils/misc/heitgerFD/heitgerFD-2012b.zip [bin/linux/FD.exe]
* (Windows) http://www.baxterai.com/utils/misc/heitgerFD/heitgerFD-2012b.zip [bin/win/FD.exe]
* (Linux) http://www.baxterai.com/utils/misc/heitgerFD/heitgerFD-2014a.zip [bin/linux/FD.exe]
* (Windows) http://www.baxterai.com/utils/misc/heitgerFD/heitgerFD-2014a.zip [bin/win/FD.exe]

Install External Package 2 - Freeglut
--------------------------------------

	(Linux Ubuntu 14.04 Only)
	sudo apt-get install freeglut3 OR;
	sudo dpkg -i freeglut3_2.8.1-1_amd64.deb
	
	(Linux Ubuntu 16.04 Only)
 	sudo apt-get install freeglut3 OR;
	sudo dpkg -i freeglut3_2.8.1-2_amd64.deb

	(Linux EL5 Only)
	yum install freeglut OR;
	rpm -i freeglut-2.4.0-7.1.el5.x86_64.rpm

	(Linux EL6 Only)
	yum install freeglut OR;
	rpm -i freeglut-2.6.0-1.el6.x86_64.rpm

	(Linux EL7 Only)
	yum install freeglut OR;
	rpm -i freeglut-2.8.1-3.el7.x86_64.rpm
 
	(Windows XP Only)
	unzip freeglut 2.4.0 (compiled).zip
	copy freeglut.dll from freeglut 2.4.0 (compiled).zip to c:\Windows\System32

	(Windows 7/8 x86_64 Only)
	unzip freeglut 2.6.0 (compiled).zip
	copy freeglut.dll from freeglut 2.6.0 (compiled) - 32bit.zip to: C:\WINDOWS\SysWOW64 
	[or System32]
	
	(Windows 10 x86_64 Only)
	unzip freeglut 2.8.1 (compiled).zip
	copy freeglut.dll from freeglut 2.8.1 (compiled) - 32bit.zip to: C:\WINDOWS\SysWOW64
	[or System32]
 
Freeglut may be downloaded via;

 * (Linux) distribution repository
 * (Windows)
	Install Visual C++ 2010 (download VS2010Express1.iso from Microsoft.com)
	download freeglut-2.8.1.tar.gz from https://sourceforge.net/projects/freeglut/files/freeglut/2.8.1/
	open freeglut-2.8.1/VisualStudio/2010/freeglut.vcxproj
	change to 'Release'
	Build Solution
	extract files from freeglut-2.8.1\VisualStudio\lib\x86 folder;
 		 copy freeglut.dll to freeglut 2.8.1 (compiled) - 32bit\System32
 		 copy freeglut.lib to freeglut 2.8.1 (compiled) - 32bit\lib
	extract files from freeglut-2.6.0/Include/GL
 		 Copy 4 files to freeglut 2.8.1 (compiled) - 32bit\include\GL


Install External Package 3 - ImageMagik
--------------------------------------

	(Linux Ubuntu 14.04 Only)
	sudo apt-get install imagemagick OR;
	sudo dpkg -i imagemagick_8%3a6.7.7.10-6ubuntu3_amd64.deb imagemagick-common_8%3a6.7.7.10-6ubuntu3_all.deb

	(Linux Ubuntu 16.04 Only)
	sudo apt-get install imagemagick OR;
	sudo dpkg -i imagemagick_8%3a6.8.9.9-7ubuntu5.1_amd64.deb imagemagick-common_8%3a6.8.9.9-7ubuntu5.1_all.deb
 
	(Linux EL5 Only)
	yum install ImageMagick OR;
	rpm -i ImageMagick-c++-6.2.8.0-4.el5_1.1.x86_64.rpm

	(Linux EL6 Only)
	yum install ImageMagick OR;
	rpm -i ImageMagick-c++-6.5.4.7-5.el6.x86_64.rpm

	(Linux EL7 Only)
	yum install ImageMagick OR;
	rpm -i ImageMagick-c++-6.7.8.9-10.el7.x86_64.rpm
 
	(Windows XP Only)
	install ImageMagick-6.5.5-4-Q16-windows-dll.exe

	(Windows 7 x86_64 Only)
	install ImageMagick-6.7.2-1-Q16-windows-x64-dll.exe (use default settings)

	(Windows 8 x86_64 Only)
	install ImageMagick-6.8.9-0-Q16-x64-dll.exe (use default settings)
	
	(Windows 10 x86_64 Only)
	install ImageMagick-6.9.3-7-Q16-x64-dll.exe (use default settings)
 
ImageMagick may be downloaded via;

* (Windows) see http://www.imagemagick.org/script/binary-releases.php#windows
 

Install External Package 4 - JPEG development libraries (Independent JPEG Group)
--------------------------------------

	(Linux Ubuntu 14.04 Only)
	sudo apt-get install libjpeg-dev OR;
	sudo dpkg -i libjpeg-dev_8c-2ubuntu8_amd64.deb

	(Linux Ubuntu 16.04 Only)
	sudo apt-get install libjpeg-turbo8-dev OR;
	sudo dpkg -i libjpeg-turbo8-dev_1.4.2-0ubuntu3_amd64.deb
	
	(Linux EL5 Only)
	Assuming EL5 Linux JPEG libraries were not preinstalled;
	yum install libjpeg libjpeg-devel OR;
	rpm -i libjpeg-6b-37.x86-64.rpm libjpeg-devel-6b-37.x86-64.rpm

	(Linux EL6 Only)
	Assuming EL6 Linux JPEG libraries were not preinstalled;
	yum install libjpeg libjpeg-devel OR;
	rpm -i libjpeg-6b-46.el6.x86_64.rpm libjpeg-devel-6b-46.el6.x86_64.rpm

	(Linux EL7 Only)
	Assuming EL7 Linux JPEG libraries were not preinstalled;
	yum install libjpeg libjpeg-devel OR;
	rpm -i libjpeg-turbo-1.2.90-5.el7.i686.rpm libjpeg-turbo-devel-1.2.90-5.el7.i686.rpm
 
	(Windows XP Only)
	[May only be required for development]
	copy jpeg.lib in JPEG\Release folder to C:\Program Files\Microsoft Visual Studio 9.0\VC\lib\
	copy jpeglib.h, jconfig.h, and jmorecfg.h in JPEG folder to C:\Program Files\Microsoft Visual Studio 9.0\VC\Include\
	ensure jpeg.lib is added to MS Visual Studio OR project - Linker - additional dependencies

	(Windows 7/8 x86_64 Only)
	[May only be required for development]
	copy jpeg.lib [in JPEG\Release folder] to C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\lib
	copy jpeglib.h, jconfig.h, and jmorecfg.h [in JPEG folder] to C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\Include\
	ensure jpeg.lib is added to MS Visual Studio OR project - Linker - additional dependencies

	(Windows 10 x86_64 Only)
	[May only be required for development]
	copy jpeg-static.lib [in libjpeg-turbo\lib folder] to C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\lib
	rename jpeg-static.lib to jpeg.lib in C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\lib
	copy jpeglib.h, jconfig.h, and jmorecfg.h [in libjpeg-turbo\include folder] to C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\Include\
	ensure jpeg.lib is added to MS Visual Studio OR project - Linker - additional dependencies
	
JPEG library may be downloaded via;

* (Windows XP/7/8) <http://www.baxterai.com/utils/misc/libjpeg/JPEG source - with visual studio 6 Sept 11aSMALL.zip> 
	Alternatively, the raw source may be downloaded from http://www.ijg.org/files/jpegsr7.zip (release 7 / 27-Jun-2009)
* (Windows 10): https://sourceforge.net/projects/libjpeg-turbo/files/1.2.90 (1.3beta1)/libjpeg-turbo-1.2.90-vc.exe

Install External Package 5a - MySQL Client
--------------------------------------

	(Linux Ubuntu 14.04 Only)
	sudo apt-get install mysql-client OR;
	sudo dpkg -i mysql-client-5.5_5-x.x-0ubuntu0.14.04.x_amd64.deb

	(Linux Ubuntu 16.04 Only)
	sudo apt-get install mysql-client OR;
	sudo dpkg -i mysql-client-5.7.13-0ubuntu0.16.04.2_amd64.deb
 
	(Linux EL5 Only)
	yum install mysql OR;
	rpm -i mysql-5.0.77-3.el5.x86_64.rpm

	(Linux EL6 x86_64 Only)
	yum install mysql OR;
	rpm -i mysql-5.1.47-4.el6.x86_64.rpm
	
	(Linux EL7 x86_64 Only)
	rpm -e akonadi-mysql
	download http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm
	rpm -i mysql-community-release-el7-5.noarch.rpm
	yum update
	...
	yum install mysql OR;
	rpm -i mysql-community-client-5.6.29-2.el7.x86_64.rpm

Install External Package 5b -  MySQL Server
--------------------------------------

**5b. Part i)**

	(Linux Ubuntu 14.04 Only) On the MySQL Server perform the following actions to initiate the server;
	sudo apt-get install mysql-server OR;
	sudo dpkg -i mysql-server-5.5_5.x.x-0ubuntu0.14.04.x_amd64.deb
	enter the mysql server root password when prompted (chooseamysqlrootpassword)

	(Linux Ubuntu 16.04 Only) On the MySQL Server perform the following actions to initiate the server;
	sudo apt-get install mysql-server OR;
	sudo dpkg -i mysql-server-5.7.13-0ubuntu0.16.04.2_amd64.deb
	enter the mysql server root password when prompted (chooseamysqlrootpassword)

	(Linux EL5 Only) On the MySQL Server perform the following actions to initiate the server;
	yum install mysql-server OR;
	rpm -i mysql-server-5.0.77-3.el5.x86_64.rpm
	chkconfig mysqld on
	/etc/init.d/mysqld start
	mysqladmin -u root password chooseamysqlrootpassword

	(Linux EL6 x86_64 Only) On the MySQL Server perform the following actions to initiate the server;
	yum install mysql-server OR;
	rpm -i mysql-server-5.1.47-4.el6.x86_64.rpm
	chkconfig mysqld on
	/etc/init.d/mysqld start
	mysqladmin -u root password chooseamysqlrootpassword

	(Linux EL7 x86_64 Only) On the MySQL Server perform the following actions to initiate the server;
	yum install mysql-server OR;
	rpm -i mysql-community-server-5.6.29-2.el7.x86_64.rpm
	systemctl enable mysqld.service
	systemctl start mysqld
	mysqladmin -u root password chooseamysqlrootpassword
 
	(Windows XP Only) On the MySQL Server perform the following actions to initiate the server;
	For example. install mysql-5.1.41-win32.msi
		{During installation perform the following configurations; select 'c include files / libraries' [for development], and select 'include bin directory in Windows PATH'}
		Click Next
		Select 'Custom' setup type. Click Next
		Select Developer Components 'C Include Files / Lib Files' - This feature and All subfeatures, will be installed on local hard drive. Click Next.
		Click Install
		Click Next, Click Next
		Leave 'Configure the MySQL Server Now' option ticked. Untick 'Register the MySQL Server now' button. click Next.
		Leave 'Detailed Configuration' selected. Click Next
		Leave 'Developer Machine' selected. Click Next
		Leave 'Multifunctional database' selected. Click Next
		Leave default installation path selected. Click Next
		Leave 'Decision Support' selected and leave '15 concurrent connections' selected. Click Next
		Leave 'Enable TCP/IP Networking' selected. Untick 'Add firewall exception for this port' (unless require network access). Leave 'Enable Strict Mode' selected. Click Next
		Leave 'Standard character set' selected. Click Next
		Select 'Include Bin Directory in Windows PATH'. Leave 'Install As Window Service', service name MySQL, and 'Launch the MySQL Server automatically' selected. Click Next
		Leave 'Modify Security Settings' selected, and enter a root password, chooseamysqlrootpassword (do not select 'enable root access from remote machines'). Click Next.
		Click Execute
		Click Finish
	the MySQL server should be initiated during installation, and a root password should be assigned
	Copy C:\Program Files\MySQL\MySQL Server 5.1\lib\libmysql.dll to working folder (location of ATOR.exe)
		[NB on Windows XP, may need to place MySQL libraries in ... otherwise follow development installation instructions]

	(Windows 7/8 x86_64 Only) On the MySQL Server perform the following actions to initiate the server;
	For example. install mysql-5.5.15-win32.msi (NB 32 bit mysql installation is required assuming Microsoft Visual Studio Express [2008/2010] with 32bit only compilation)
		{During installation ensure the following configurations; select 'c include files / libraries' [for development], and select 'include bin directory in Windows PATH'}
		Click Next
		Select 'Custom' setup type. Click Next
		Select Developer Components 'Client C API' - will be installed on local hard drive. Click Next.
		Click Install
		Click Next, Click Next, etc to Advertisments
		Leave 'Configure the MySQL Server Now' option ticked.  click Finish.
		Click Next
		Leave 'Detailed Configuration' selected. Click Next
		Leave 'Developer Machine' selected. Click Next
		Leave 'Multifunctional database' selected. Click Next
		Leave default installation path selected. Click Next
		Leave 'Decision Support' selected and leave '15 concurrent connections' selected. Click Next
		Leave 'Enable TCP/IP Networking' selected. Leave Unticked 'Add firewall exception for this port' (unless require network access). Leave 'Enable Strict Mode' selected. Click Next
		Leave 'Standard character set' selected. Click Next
		Select 'Include Bin Directory in Windows PATH'. Leave 'Install As Window Service', service name MySQL, and 'Launch the MySQL Server automatically' selected. Click Next
		Leave 'Modify Security Settings' selected, and enter a root password, chooseamysqlrootpassword (do not select 'enable root access from remote machines'). Click Next.
		Click Execute
		Click Finish
	the MySQL server should be initiated during installation, and a root password should be assigned
	Copy C:\Program Files (x86)\MySQL\MySQL Server 5.5\lib\libmysql.dll to working folder (location of ATOR.exe)
	ensure jpeg.lib is added to MS Visual Studio OR project - Linker - additional dependencies

	(Windows 10 x86_64 Only) On the MySQL Server perform the following actions to initiate the server;
	For example. install mysql-installer-community-5.6.28.0.msi (MySQL can be downloaded from http://dev.mysql.com/downloads/windows/installer/5.6.html)
		Select "I accept the license terms". Click Next
		Select Custom. Click Next.
		Add MySQL Servers - MySQL Server - MySQL Server 5.6 - MySQL Server 5.6.28 - X86 (ie 32bit server). Click Next.
			Alternatively, a 64 bit MySQL server could be installed so long as the MySQL client libraries added to VC match the compilation version of OR (ie 32bit).
			These can be downloaded separately here; http://dev.mysql.com/downloads/mysql/ (within mysql-5.6.29-win32.zip).
		Click Execute
		Click Next, Click Next, to Type and Networking
		(Type and Networking) Leave Config Type: 'Developer Machine' selected.
		(Type and Networking) Leave Connectivity 'TCP/IP' selected. Untick 'Open Firewall port for network access'.
		(Type and Networking) Click Next
		(Account and Roles) Set MySQL root password, chooseamysqlrootpassword. Click next
		(Windows Service) Click next
		Execute
		Rightclick on Startmenu - Control Panel - System and Security - System - Advanced System Settings - environment variables - system variables - Path - edit - New
			add "C:\Program Files (x86)\MySQL\MySQL Server 5.6\bin"
		Copy C:\Program Files (x86)\MySQL\MySQL Server 5.6\lib\libmysql.dll to working folder (location of ATOR.exe)
		Create folder C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\mysql
		Copy all files in C:\Program Files (x86)\MySQL\MySQL Server 5.6\Include to C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\mysql
		Copy all files in C:\Program Files (x86)\MySQL\MySQL Server 5.6\lib to C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\lib
 
	Restart PC

**5b. Part ii)**

	(Linux or Windows) load the BAI template tables into the MySQL server's objectRecog database:

	Either A) create them automatically using the following method;
		Open Command Line
			edit createBAIORmysqlDatabase.sql (from ATOR source) and specify MYSQLUSERNAME and MYSQLPASSWORD 
			Linux EL5/EL6/Ubuntu 14.04:
				open terminal (system - gnome-terminal)
				cd /home/user/pathofcreateBAIORmysqlDatabase/
				mysql -u root -p < createBAIORmysqlDatabase.sql
			Windows:
				open command prompt (Start - All Programs - Accessories - Command Prompt)
				cd X:/.../pathofcreateBAIORmysqlDatabase/
				mysql -u root -p < createBAIORmysqlDatabase.sql
				restart computer

			Note createBAIORmysqlDatabase.sql contains the following text;

			CREATE DATABASE objectRecog;
			CREATE USER 'MYSQLUSERNAME'@'localhost' IDENTIFIED BY 'MYSQLPASSWORD';
			GRANT ALL ON *.* TO 'MYSQLUSERNAME'@'localhost';
			use objectRecog;

			CREATE TABLE s (ID BIGINT, PRIMARY KEY (ID));
			ALTER TABLE s ADD COLUMN objectName TEXT;
			ALTER TABLE s ADD COLUMN objectNum BIGINT;
			ALTER TABLE s ADD COLUMN vNum SMALLINT;
			ALTER TABLE s ADD COLUMN zNum TINYINT;
			ALTER TABLE s ADD COLUMN pNum INT;
			ALTER TABLE s ADD COLUMN sNum TINYINT;
			ALTER TABLE s ADD COLUMN pBIndex1 TINYINT;
			ALTER TABLE s ADD COLUMN pxT1 FLOAT;
			ALTER TABLE s ADD COLUMN pyT1 FLOAT;
			ALTER TABLE s ADD COLUMN pzT1 FLOAT;
			ALTER TABLE s ADD COLUMN px1 FLOAT;
			ALTER TABLE s ADD COLUMN py1 FLOAT;
			ALTER TABLE s ADD COLUMN pz1 FLOAT;
			ALTER TABLE s ADD COLUMN pBIndex2 TINYINT;
			ALTER TABLE s ADD COLUMN pxT2 FLOAT;
			ALTER TABLE s ADD COLUMN pyT2 FLOAT;
			ALTER TABLE s ADD COLUMN pzT2 FLOAT;
			ALTER TABLE s ADD COLUMN px2 FLOAT;
			ALTER TABLE s ADD COLUMN py2 FLOAT;
			ALTER TABLE s ADD COLUMN pz2 FLOAT;
			ALTER TABLE s ADD COLUMN pBIndex3 TINYINT;
			ALTER TABLE s ADD COLUMN pxT3 FLOAT;
			ALTER TABLE s ADD COLUMN pyT3 FLOAT;
			ALTER TABLE s ADD COLUMN pzT3 FLOAT;
			ALTER TABLE s ADD COLUMN px3 FLOAT;
			ALTER TABLE s ADD COLUMN py3 FLOAT;
			ALTER TABLE s ADD COLUMN pz3 FLOAT;
			ALTER TABLE s ADD COLUMN pBIndex4 TINYINT;
			ALTER TABLE s ADD COLUMN pxT4 FLOAT;
			ALTER TABLE s ADD COLUMN pyT4 FLOAT;
			ALTER TABLE s ADD COLUMN pzT4 FLOAT;
			ALTER TABLE s ADD COLUMN px4 FLOAT;
			ALTER TABLE s ADD COLUMN py4 FLOAT;
			ALTER TABLE s ADD COLUMN pz4 FLOAT;
			ALTER TABLE s ADD COLUMN pBIndex5 TINYINT;
			ALTER TABLE s ADD COLUMN pxT5 FLOAT;
			ALTER TABLE s ADD COLUMN pyT5 FLOAT;
			ALTER TABLE s ADD COLUMN pzT5 FLOAT;
			ALTER TABLE s ADD COLUMN px5 FLOAT;
			ALTER TABLE s ADD COLUMN py5 FLOAT;
			ALTER TABLE s ADD COLUMN pz5 FLOAT;
			ALTER TABLE s ADD COLUMN pBIndex6 TINYINT;
			ALTER TABLE s ADD COLUMN pxT6 FLOAT;
			ALTER TABLE s ADD COLUMN pyT6 FLOAT;
			ALTER TABLE s ADD COLUMN pzT6 FLOAT;
			ALTER TABLE s ADD COLUMN px6 FLOAT;
			ALTER TABLE s ADD COLUMN py6 FLOAT;
			ALTER TABLE s ADD COLUMN pz6 FLOAT;
			ALTER TABLE s ADD COLUMN pBIndex7 TINYINT;
			ALTER TABLE s ADD COLUMN pxT7 FLOAT;
			ALTER TABLE s ADD COLUMN pyT7 FLOAT;
			ALTER TABLE s ADD COLUMN pzT7 FLOAT;
			ALTER TABLE s ADD COLUMN px7 FLOAT;
			ALTER TABLE s ADD COLUMN py7 FLOAT;
			ALTER TABLE s ADD COLUMN pz7 FLOAT;
			ALTER TABLE s ADD COLUMN pBIndex8 TINYINT;
			ALTER TABLE s ADD COLUMN pxT8 FLOAT;
			ALTER TABLE s ADD COLUMN pyT8 FLOAT;
			ALTER TABLE s ADD COLUMN pzT8 FLOAT;
			ALTER TABLE s ADD COLUMN px8 FLOAT;
			ALTER TABLE s ADD COLUMN py8 FLOAT;
			ALTER TABLE s ADD COLUMN pz8 FLOAT;
			ALTER TABLE s ADD COLUMN pBIndex9 TINYINT;
			ALTER TABLE s ADD COLUMN pxT9 FLOAT;
			ALTER TABLE s ADD COLUMN pyT9 FLOAT;
			ALTER TABLE s ADD COLUMN pzT9 FLOAT;
			ALTER TABLE s ADD COLUMN px9 FLOAT;
			ALTER TABLE s ADD COLUMN py9 FLOAT;
			ALTER TABLE s ADD COLUMN pz9 FLOAT;
			ALTER TABLE s ADD COLUMN pBIndex10 TINYINT;
			ALTER TABLE s ADD COLUMN pxT10 FLOAT;
			ALTER TABLE s ADD COLUMN pyT10 FLOAT;
			ALTER TABLE s ADD COLUMN pzT10 FLOAT;
			ALTER TABLE s ADD COLUMN px10 FLOAT;
			ALTER TABLE s ADD COLUMN py10 FLOAT;
			ALTER TABLE s ADD COLUMN pz10 FLOAT;
			ALTER TABLE s ADD COLUMN pBinx1 TINYINT;
			ALTER TABLE s ADD COLUMN pBiny1 TINYINT;
			ALTER TABLE s ADD COLUMN pBinx2 TINYINT;
			ALTER TABLE s ADD COLUMN pBiny2 TINYINT;
			ALTER TABLE s ADD COLUMN pBinx3 TINYINT;
			ALTER TABLE s ADD COLUMN pBiny3 TINYINT;
			ALTER TABLE s ADD COLUMN pBinxy INT;
			ALTER TABLE s ADD COLUMN caABin TINYINT;
			ALTER TABLE s ADD COLUMN caBBin TINYINT;
			ALTER TABLE s ADD COLUMN caCBin TINYINT;
			ALTER TABLE s ADD COLUMN caBin INT;
			ALTER TABLE s ADD COLUMN d0 TINYINT;
			ALTER TABLE s ADD COLUMN d1 TINYINT;
			ALTER TABLE s ADD COLUMN d2 TINYINT;
			ALTER TABLE s ADD COLUMN d3 TINYINT;
			ALTER TABLE s ADD COLUMN d4 TINYINT;
			ALTER TABLE s ADD COLUMN d5 TINYINT;
			ALTER TABLE s ADD COLUMN d6 TINYINT;
			ALTER TABLE s ADD COLUMN d7 TINYINT;
			ALTER TABLE s ADD COLUMN d8 TINYINT;
			ALTER TABLE s ADD COLUMN d9 TINYINT;
			ALTER TABLE s ADD COLUMN d10 TINYINT;
			ALTER TABLE s ADD COLUMN d11 TINYINT;
			ALTER TABLE s ADD COLUMN d12 TINYINT;
			ALTER TABLE s ADD COLUMN d13 TINYINT;
			ALTER TABLE s ADD COLUMN d14 TINYINT;
			ALTER TABLE s ADD COLUMN d15 TINYINT;
			ALTER TABLE s ADD COLUMN dBin BIGINT;
			ALTER TABLE s ADD COLUMN alltext TEXT;
			ALTER TABLE s ADD COLUMN colAvgBin BIGINT;

			CREATE TABLE st LIKE s;

			CREATE INDEX pBinxyIndex ON s (pBinxy);
			CREATE INDEX colAvgBinIndex ON s (colAvgBin);
			CREATE INDEX dBinIndex ON s (dBin);
			if not using decision tree code;
				CREATE INDEX d0Index ON s (d0);
				CREATE INDEX d1Index ON s (d1);
				CREATE INDEX d2Index ON s (d2);
				CREATE INDEX d3Index ON s (d3);
				CREATE INDEX d4Index ON s (d4);
				CREATE INDEX d5Index ON s (d5);
				CREATE INDEX d6Index ON s (d6);
				CREATE INDEX d7Index ON s (d7);
				CREATE INDEX pBinx1Index ON s (pBinx1);
				CREATE INDEX pBiny1Index ON s (pBiny1);
				CREATE INDEX pBinx2Index ON s (pBinx2);
				CREATE INDEX pBiny2Index ON s (pBiny2);

			CREATE INDEX objectNameIndex ON st (objectName(10));
			CREATE INDEX objectNumIndex ON st (objectNum);
			CREATE INDEX vNumIndex ON st (vNum);
			CREATE INDEX zNumIndex ON st (zNum);
			CREATE INDEX pNumIndex ON st (pNum);
			CREATE INDEX sNumIndex ON st (sNum);

			CREATE TABLE dt (ID BIGINT, PRIMARY KEY (ID));

			ALTER TABLE dt ADD COLUMN srID BIGINT;
			ALTER TABLE dt ADD COLUMN dtBin TINYTEXT;	[OLD: VARCHAR]

			CREATE INDEX dtBinIndex ON dt (dtBin(60));

	or B) create them manually using OpenOffice.org Base via the following method;
		Open Command Line
			Linux:
				open terminal (system - gnome-terminal)
			Windows
				open command prompt (Start - All Programs - Accessories - Command Prompt)
		mysql -u root -p
		enter root password previously assigned during Mysql server installation, chooseamysqlrootpassword
		CREATE DATABASE objectRecog;
		CREATE USER 'MYSQLUSERNAME'@'localhost' IDENTIFIED BY 'MYSQLPASSWORD';
		GRANT ALL ON *.* TO 'MYSQLUSERNAME'@'localhost';
		exit (exit mysql command line interface)
		Install OpenOffice.org Base MySQL Access Point (this is a useful procedure for developers, even if they install the mysql database via the script/A);
			Install Java Jave Run-time environment (JRE):
				Linux Ubuntu:
					sudo apt-get install openjdk-7-jdk
				Linux EL5/EL6:
					yum install java-1.6.0-openjdk java-1.6.0-openjdk-devel
				Windows
					install jre-6u20-windows-i586-s.exe
			on either Platform (windows or Linux);
				Windows XP: extract mysql-connector-java-5.1.10.zip, and copy mysql-connector-java-5.1.10-bin.jar to a permanent folder
				Windows 7/8: extract mysql-connector-java-5.1.17.zip, and copy mysql-connector-java-5.1.17-bin.jar to a permanent folder
				Windows 10: extract mysql-connector-java-5.1.xx.zip, and copy mysql-connector-java-5.1.xx-bin.jar to a permanent folder
					(NB MySQL Connector J can be downloaded from http://dev.mysql.com/downloads/connector/j/)
			Open OpenOffice.org Base - create new database [default settings]
			Tools - Options - Java - Class path - Add Archive (add mysql-connector-java-5.1.10-bin.jar)
			Close OpenOffice.org completely (including quickstarter if Windows)
			Open OpenOffice.org Base
			Connect to an existing database (JDBC). Click Next
			enter Datasource URL; jdbc:mysql://localhost:3306/objectRecog. enter JDBC driver class; com.mysql.jdbc.Driver. Click 'test class'. Click Next
			enter mysql database username (MYSQLUSERNAME), and click 'password required'. click 'Test Connection'. Click 'Next'
			ensure 'Yes, register the database for me' is selected. Ensure 'open the database for editing' is selected. Click 'Next'
			When asked, type a OpenOffice.org Base database filename, eg 'objectRecogMySQLDatabaseOpenOfficeFrontEnd'
		Now create the object recognition tables;
		create table called 's'
		edit s
		create the following fields;
			ID			BigInt [BIGINT] - right click on row and select primary key
			objectName		Text [VARCHAR]		{maybe should be TINYTEXT in the future}
			objectNum		BigInt [BIGINT]
			vNum			Small Integer [SMALLINT]
			zNum			Tiny Integer [TINYINT]
			pNum			Integer [INT]
			sNum			Tiny Integer [TINYINT]
			repeat for Q = 1,2,3,4, ... 10;
				pBIndexQ	Tiny Integer [TINYINT]
				pxTQ		Real [FLOAT]
				pyTQ		Real [FLOAT]
				pzTQ		Real [FLOAT]
				pxQ			Real [FLOAT]
				pyQ			Real [FLOAT]
				pzQ			Real [FLOAT]
			repeat for Q = 1,2,3;
				pBinxQ		Tiny Integer [TINYINT]
				pBinyQ		Tiny Integer [TINYINT]
			pBinxy			Integer [INT]
			caABin		Tiny Integer [TINYINT]
			caBBin		Tiny Integer [TINYINT]
			caCBin		Tiny Integer [TINYINT]
			caBin		Integer [INT]
			repeat for Q = 0,2,3 ... 15;
				dQ			Tiny Integer [TINYINT]
			dBin			BigInt [BIGINT]
			repeat for Q = A,B,C, S = 0,1...7, T = 0,1...7;
				simQxSyT		Tiny Integer [TINYINT]
			alltext					Memo [TEXT] {16bit num characters}
			save and close table
		edit s
			s Design
				assign primary key to ID (should already be assigned)
				add additional indexes for pBinxy, colAvgBin, dBin
		copy s table, paste as st
		edit st
			st Design
				assign primary key to ID (should already be assigned)
				add additional indexes for objectName, objectNum, vNum, zNum, pNum, sNum
		create table called 'dt'
		edit dt
		create the following fields;
			ID			BigInt [BIGINT] - right click on row and select primary key
			srID			BigInt [BIGINT]
			dtBin			TINYTEXT

MySQL Server+Client may be downloaded via;

* (Windows) http://dev.mysql.com/downloads/


OpenATOR Development Dependencies Installation
=================================

Unzip Source Archive
--------------------------------------

Ensure that all source ANSI files are either Windows/PC (ASCII) or UNIX formatted
--------------------------------------

	(Linux Only)
	dos2unix *.txt *.ldr *.tal *.DAT *.dat *.data *.xml *.backup

	(Windows Only)
	ToDos.exe *.txt *.ldr *.DAT *.dat *.data *.xml *.backup
		[download convert.zip from http://www.textpad.com/add-ons/]

Install Compiler
--------------------------------------

	(Linux Only)
	N/A (GCC already installed)

	(Windows XP Only)
	Install MS Visual Studio C++ 2008 Express Edition (VS2008ExpressWithSP1ENUX.iso / vcsetup.exe / vcsetup2008.exe)

	(Windows 7/8/10 x86_64 Only)
	Install MS Visual Studio C++ 2010 Express Edition (VS2010Express1.iso / vcsetup.exe)


Install External Package 1 - Heitger Feature Detection (FD)
--------------------------------------

	(Linux Only)
	nedit FDdefs.h, and uncomment the LINUX preprocessor def
	./compileFD.bat
	This will create FD.exe in the current folder
 
	(Windows Only)
	Open FD.sln using MS Visual Studio C++ 2008/2010 Express Edition
	edit FDdefs.h, and comment out the LINUX preprocessor def
	Build All
	This will create FD.exe in the Release folder
 
This version of Heitger FD may be downloaded via;

* (Linux) http://www.baxterai.com/utils/misc/heitgerFD/heitgerFD-2012b.zip [bin/linux/FD.exe]
* (Windows) http://www.baxterai.com/utils/misc/heitgerFD/heitgerFD-2012b.zip [bin/win/FD.exe]
* (Linux) http://www.baxterai.com/utils/misc/heitgerFD/heitgerFD-2014a.zip [bin/linux/FD.exe]
* (Windows) http://www.baxterai.com/utils/misc/heitgerFD/heitgerFD-2014a.zip [bin/win/FD.exe]


Install External Package 2 - Freeglut development libraries
--------------------------------------

	(Linux Ubuntu 14.04 Only)
	sudo apt-get install freeglut3-dev OR;
	sudo dpkg -i freeglut3-dev_2.8.1-1_amd64.deb

	(Linux Ubuntu 16.04 Only)
	sudo apt-get install freeglut3-dev OR;
	sudo dpkg -i freeglut3-dev_2.8.1-2_amd64.deb
	
	(Linux EL5 Only)
	yum install freeglut-devel OR;
	rpm - i freeglut-devel-2.4.0-7.1.el5.x86_64.rpm

	(Linux EL6 Only)
	yum install freeglut-devel OR;
	rpm -i freeglut-devel-2.6.0-1.el6.x86_64.rpm

	(Linux EL7 Only)
	yum install freeglut-devel OR;
	rpm -i freeglut-devel-2.8.1-3.el7.x86_64.rpm
 
	(Windows XP Only);
	unpack source code freeglut 2.4.0 (compiled).zip
	copy freeglut.h to: C:\Program Files\Microsoft Visual Studio 9.0\VC\include\GL\ (note: you'll have to create the GL folder)
	copy freeglut_ext.h to: C:\Program Files\Microsoft Visual Studio 9.0\VC\include\GL\
	copy freeglut_std.h to: C:\Program Files\Microsoft Visual Studio 9.0\VC\include\GL\
	copy freeglut.lib to: C:\Program Files\Microsoft Visual Studio 9.0\VC\lib\
	copy freeglut.dll to: C:\WINDOWS\system32\

	(Windows 7/8 x86_64 Only);
	unpack source code freeglut 2.6.0 (compiled) - 32bit.zip
	copy freeglut.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\ (note: you'll have to create the GL folder)
	copy freeglut_ext.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\
	copy freeglut_std.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\
	copy freeglut.lib to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\lib\
	copy freeglut.dll to: C:\WINDOWS\SysWOW64 [or System32]

	(Windows 10 x86_64 Only);
	unpack source code freeglut 2.8.1 (compiled) - 32bit.zip
	copy freeglut.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\ (note: you'll have to create the GL folder)
	copy freeglut_ext.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\
	copy freeglut_std.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\
	copy freeglut.lib to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\lib\
	copy freeglut.dll to: C:\WINDOWS\SysWOW64 [or System32]
 
Freeglut may be downloaded via;

* (Linux) distribution repository
* (Windows)
	Install Visual C++ 2010 (download VS2010Express1.iso from Microsoft.com)
	download freeglut-2.8.1.tar.gz from https://sourceforge.net/projects/freeglut/files/freeglut/2.8.1/
	open freeglut-2.8.1/VisualStudio/2010/freeglut.vcxproj
	change to 'Release'
	Build Solution
	extract files from freeglut-2.8.1\VisualStudio\lib\x86 folder;
		copy freeglut.dll to freeglut 2.8.1 (compiled) - 32bit\System32
		copy freeglut.lib to freeglut 2.8.1 (compiled) - 32bit\lib
	extract files from freeglut-2.6.0/Include/GL
		Copy 4 files to freeglut 2.8.1 (compiled) - 32bit\include\GL

Install External Package 3 -  ImageMagik
--------------------------------------

No further installation required for development (ImageMagik is called externally rather than linked)
	

Install External Package 4 -  JPEG development libraries (Independent JPEG Group)
--------------------------------------

	(Linux Ubuntu 14.04 Only)
	sudo apt-get install libjpeg-dev OR;
	sudo dpkg -i libjpeg-dev_8c-2ubuntu8_amd64.deb

	(Linux Ubuntu 16.04 Only)
	sudo apt-get install libjpeg-turbo8-dev OR;
	sudo dpkg -i libjpeg-turbo8-dev_1.4.2-0ubuntu3_amd64.deb
 
	(Linux EL5 Only);
	yum install libjpeg libjpeg-devel OR;
	rpm - i libjpeg-devel-6b-37.x86-64.rpm

	(Linux EL6 Only);
	yum install libjpeg libjpeg-devel OR;
	rpm - i libjpeg-devel-6b-46.el6.x86_64.rpm

	(Linux EL7 Only);
	yum install libjpeg-devel OR;
	rpm - i libjpeg-turbo-devel-1.2.90-5.el7.x86_64.rpm
 
	(Windows XP / Windows 7 x86_64 / Windows 8 x86_64 Only)
	Build JPEG Libraries from source;
		Either A) unzip the BAI JPEG development package, Eg 'JPEG source - with visual studio 6 Sept 11aSMALL.zip'
			copy jconfig.h.microsoftvisualstudio jconfig.h (ie, overwrite jconfig.h with jconfig.h.microsoftvisualstudio)
		Or B);
			unpack source code jpegsrc.v7.zip
			copy jconfig.h.microsoftvisualstudio jconfig.h (ie, overwrite jconfig.h with jconfig.h.microsoftvisualstudio)
			rename makeasln.vc9 to JPEG.sln
			rename makecvcp.vc9 to cjpeg.vcproj
			rename makedvcp.vc9 to djpeg.vcproj
			rename maketvcp.vc9 to jpegtran.vcproj
			rename makervcp.vc9 to rdjpgcom.vcproj
			rename makewvcp.vc9 to wrjpgcom.vcproj
			rename makecvcp.vc9 to jpeg.vcproj
			create example.vcproj
			open JPEG.sln and edit it to include all of the above projects [make copies of those that already exist and modify them accordingly]
		open JPEG.sln
		Build All
		(this will create a jpeg.lib in the primary Release folder, and create example.exe)
		copy jpeg.lib in JPEG\Release folder to C:\Program Files\Microsoft Visual Studio x.0\VC\lib\
		copy jpeglib.h, jconfig.h, and jmorecfg.h in JPEG folder to C:\Program Files\Microsoft Visual Studio x.0\VC\Include\
		ensure jpeg.lib is added to MS Visual Studio OR project - Linker - additional dependencies

	(Windows 10 x86_64 Only)
	copy jpeg.lib [in libjpeg-turbo\lib folder] to C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\lib
	copy jpeglib.h, jconfig.h, and jmorecfg.h [in libjpeg-turbo\include folder] to C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\Include\
	ensure jpeg.lib is added to MS Visual Studio OR project - Linker - additional dependencies	
	
	
JPEG library may be downloaded via;

* (Windows XP/7/8) <http://www.baxterai.com/utils/misc/libjpeg/JPEG source - with visual studio 6 Sept 11aSMALL.zip> 
	Alternatively, the raw source may be downloaded from http://www.ijg.org/files/jpegsr7.zip (release 7 / 27-Jun-2009)
* (Windows 10): https://sourceforge.net/projects/libjpeg-turbo/files/1.2.90 (1.3beta1)/libjpeg-turbo-1.2.90-vc.exe

Install External Package 5 -  Install MySQL Development Libraries
--------------------------------------

	(Linux Ubuntu 14.04 Only)
	sudo apt-get install libmysqlclient-dev OR;
	sudo dpkg -i libmysqlclient-dev_5.5.x-0ubuntu0.14.04.x_amd64

	(Linux Ubuntu 16.04 Only)
	sudo apt-get install libmysqlclient-dev OR;
	sudo dpkg -i libmysqlclient-dev-5.7.13-0ubuntu0.16.04.2_amd64.deb

	(Linux EL5 Only)
	yum install mysql-devel OR;
	rpm -i mysql-devel-5.0.77-3.el5.x86_64.rpm

	(Linux EL6 Only)
	yum install mysql-devel OR;
	rpm -i mysql-devel-5.1.52-1.el6_0.1.i686.rpm

	(Linux EL7 Only)
	yum install mysql-devel OR;
	rpm -i mysql-community-devel-5.6.29-2.el7.x86_64.rpm
 
	(Windows XP Only)
	copy C:\Program Files\MySQL\MySQL Server 5.1\lib\libmysql.lib and libmysql.dll to C:\Program Files\Microsoft Visual Studio 9.0\VC\Lib\
	create folder C:\Program Files\Microsoft Visual Studio 9.0\VC\Include\mysql\
	copy all files in C:\Program Files\MySQL\MySQL Server 5.1\include\ folder to C:\Program Files\Microsoft Visual Studio 9.0\VC\Include\mysql\
	ensure libmysql.lib is added to MS Visual Studio OR project - Linker - additional dependencies
	Copy C:\Program Files\MySQL\MySQL Server 5.1\lib\libmysql.dll to working folder (location of ATOR.exe)

	(Windows 7/8/10 x86_64 Only)
	copy C:\Program Files (x86)\MySQL\MySQL Server 5.5\lib\libmysql.lib and libmysql.dll to C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\lib\
	create folder C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\mysql\
	copy all files in C:\Program Files (x86)\MySQL\MySQL Server 5.5\include\ folder to C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\mysql\
	ensure libmysql.lib is added to MS Visual Studio OR project - Linker - additional dependencies
	Copy C:\Program Files (x86)\MySQL\MySQL Server 5.5\lib\libmysql.dll to working folder (location of ATOR.exe) 

MySQL Server+Client may be downloaded via;

* (Windows) http://dev.mysql.com/downloads/


OpenATOR Compilation
=================================
	
	Compile OpenATOR.exe

	(Linux Only)
	open SHAREDglobalDefs.hpp,
		ensure #define LINUX is added
		ensure only #define COMPILE_OPEN_ATOR is uncommented
	cp makefile.OpenATOR makefile
	./clear.bat (rm *.o)
	make

	(Windows Only)
	open SHAREDglobalDefs.hpp
		ensure #define LINUX is commented out
		ensure only #define COMPILE_OPEN_ATOR is uncommented
	Open OR.sln
	Build All

*Important preprocessor definitions to consider before compilation;*

	#define LINUX
