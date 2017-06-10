Usage Instructions
=================================

* Install all necessary [[Dependencies]] for OpenATOR
* Download and extract the OpenATOR binary for your platform (Linux / Windows) (or alternatively, download the OpenATOR source and compile your own executable)
* Place the ATORrules.xml file if existent in your input folder (e.g. folder containing OpenATOR.exe)
* Execute the program based upon the command line requirements

Usage Example(s)
=================================

The OpenATOR "examples" folder contains prominent examples of OpenATOR usage (along with respective input files);

* [OpenORexampleInput-04May2014.zip](https://sourceforge.net/projects/openor/files/examples/OpenORexampleInput-04May2014.zip) - OpenATOR Examples

e.g. Part A

Linux:

	./OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house2DOD -imageext .png -width 768 -height 576 -cleartrain -outputfolder "/home/systemusername/source" -exefolder "/home/systemusername/source" -inputfolder "/home/systemusername/source" -dbfolder "/home/systemusername/source/ORfsdatabase"
	./OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown2DOD1 -imageext .png -width 768 -height 576 -outputfolder "/home/systemusername/source" -exefolder "/home/systemusername/source" -inputfolder "/home/systemusername/source" -dbfolder "/home/systemusername/source/ORfsdatabase"
	./OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house2DOD -imageext .png -width 768 -height 576 -view 1 -outputfolder "/home/systemusername/source" -exefolder "/home/systemusername/source" -inputfolder "/home/systemusername/source" -dbfolder "/home/systemusername/source/ORfsdatabase"

	./OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house3DOD -od3 -cleartrain -multview multViewList3DOD.txt -outputfolder "/home/systemusername/source" -exefolder "/home/systemusername/source" -inputfolder "/home/systemusername/source" -dbfolder "/home/systemusername/source/ORfsdatabase"

	./OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house3DOD -imageext .png -width 400 -height 400 -od3 -depthext .depth.png -cleartrain -outputfolder "/home/systemusername/source" -exefolder "/home/systemusername/source" -inputfolder "/home/systemusername/source" -dbfolder "/home/systemusername/source/ORfsdatabase"
	./OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house3DOD -imageext .png -width 400 -height 400 -od3 -depthext .depth.png -view 1 -outputfolder "/home/systemusername/source" -exefolder "/home/systemusername/source" -inputfolder "/home/systemusername/source" -dbfolder "/home/systemusername/source/ORfsdatabase"

	./OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house2DOD -imageext .png -width 768 -height 576 -cleartrain -outputfolder "/home/systemusername/source" -exefolder "/home/systemusername/source" -inputfolder "/home/systemusername/source" -dbfolder "/home/systemusername/source/ORfsdatabase"
	./OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house2DOD -imageext .png -width 768 -height 576 -view 1 -outputfolder "/home/systemusername/source" -exefolder "/home/systemusername/source" -inputfolder "/home/systemusername/source" -dbfolder "/home/systemusername/source/ORfsdatabase"

Windows:

	OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house2DOD -imageext .png -width 768 -height 576 -cleartrain -outputfolder "C:/Files/source" -exefolder "C:/Files/source" -inputfolder "C:/Files/source" -dbfolder "C:/Files/source/ORfsdatabase"
	OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown2DOD1 -imageext .png -width 768 -height 576 -outputfolder "C:/Files/source" -exefolder "C:/Files/source" -inputfolder "C:/Files/source" -dbfolder "C:/Files/source/ORfsdatabase"
	OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house2DOD -imageext .png -width 768 -height 576 -view 1 -outputfolder "C:/Files/source" -exefolder "C:/Files/source" -inputfolder "C:/Files/source" -dbfolder "C:/Files/source/ORfsdatabase"

	OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house3DOD -od3 -cleartrain -multview multViewList3DOD.txt -outputfolder "C:/Files/source" -exefolder "C:/Files/source" -inputfolder "C:/Files/source" -dbfolder "C:/Files/source/ORfsdatabase"

	OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house3DOD -imageext .png -width 400 -height 400 -od3 -depthext .depth.png -cleartrain -outputfolder "C:/Files/source" -exefolder "C:/Files/source" -inputfolder "C:/Files/source" -dbfolder "C:/Files/source/ORfsdatabase"
	OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house3DOD -imageext .png -width 400 -height 400 -od3 -depthext .depth.png -view 1 -outputfolder "C:/Files/source" -exefolder "C:/Files/source" -inputfolder "C:/Files/source" -dbfolder "C:/Files/source/ORfsdatabase"

	OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house2DOD -imageext .png -width 768 -height 576 -cleartrain -outputfolder "C:/Files/source" -exefolder "C:/Files/source" -inputfolder "C:/Files/source" -dbfolder "C:/Files/source/ORfsdatabase"
	OpenATOR.exe -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house2DOD -imageext .png -width 768 -height 576 -view 1 -outputfolder "C:/Files/source" -exefolder "C:/Files/source" -inputfolder "C:/Files/source" -dbfolder "C:/Files/source/ORfsdatabase"


e.g. Part B

1a (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house2DOD1 -imageext .png -width 768 -height 576 -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house2DOD2 -imageext .png -width 768 -height 576 -dbfolder "/home/systemusername/source/ORfsdatabase"

1b (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house3DOD1 -imageext .png -width 400 -height 400 -od3 -depthext .depth.png -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house3DOD2 -imageext .png -width 400 -height 400 -od3 -depthext .depth.png -dbfolder "/home/systemusername/source/ORfsdatabase"

2a (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house2DOD1 -imageext .png -width 768 -height 576 -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house2DOD2 -imageext .png -width 768 -height 576 -view 1 -dbfolder "/home/systemusername/source/ORfsdatabase"

2b (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house3DOD1 -imageext .png -width 400 -height 400 -od3 -depthext .depth.png -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house3DOD2 -imageext .png -width 400 -height 400 -view 1 -od3 -depthext .depth.png -dbfolder "/home/systemusername/source/ORfsdatabase"

3a (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house2DOD1 -imageext .png -width 768 -height 576 -view 1 -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house2DOD2 -imageext .png -width 768 -height 576 -view 1 -dbfolder "/home/systemusername/source/ORfsdatabase"

3b (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house3DOD1 -imageext .png -width 400 -height 400 -view 1 -od3 -depthext .depth.png -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house3DOD2 -imageext .png -width 400 -height 400 -view 1 -od3 -depthext .depth.png -dbfolder "/home/systemusername/source/ORfsdatabase"

4a (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house2DOD1 -multview 4atrainMultViewListHouse2DOD1.txt -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house2DOD2 -multview 4atestMultViewListHouse2DOD2.txt -dbfolder "/home/systemusername/source/ORfsdatabase"

4b (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house3DOD1 -od3 -multview 4btrainMultViewListHouse3DOD1.txt -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house3DOD2 -od3 -multview 4btestMultViewListHouse3DOD2.txt -dbfolder "/home/systemusername/source/ORfsdatabase"

5a (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house2DOD1 -imageext .png -width 768 -height 576 -view 1 -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house2DOD1 -imageext .png -width 768 -height 576 -view 2 -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house2DOD2 -imageext .png -width 768 -height 576 -view 1 -dbfolder "/home/systemusername/source/ORfsdatabase"

5b (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house3DOD1 -imageext .png -width 400 -height 400 -view 1 -od3 -depthext .depth.png -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object house3DOD1 -imageext .png -width 400 -height 400 -view 2 -od3 -depthext .depth.png -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house3DOD2 -imageext .png -width 400 -height 400 -view 1 -od3 -depthext .depth.png -dbfolder "/home/systemusername/source/ORfsdatabase"

6a (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown2DOD1 -imageext .png -width 768 -height 576 -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown2DOD2 -imageext .png -width 768 -height 576 -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object train2DOD -imageext .png -width 768 -height 576 -dbfolder "/home/systemusername/source/ORfsdatabase"

6b (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown3DOD1 -imageext .png -width 400 -height 400 -od3 -depthext .depth.png -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown3DOD2 -imageext .png -width 400 -height 400 -od3 -depthext .depth.png -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house3DOD2 -imageext .png -width 400 -height 400 -view 1 -od3 -depthext .depth.png -dbfolder "/home/systemusername/source/ORfsdatabase"

7a (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown2DOD1 -imageext .png -width 768 -height 576 -view 1 -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown2DOD1 -imageext .png -width 768 -height 576 -view 2 -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown2DOD2 -imageext .png -width 768 -height 576 -view 1 -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house2DOD2 -imageext .png -width 768 -height 576 -view 1 -dbfolder "/home/systemusername/source/ORfsdatabase"

7b (train + test)

	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown3DOD1 -imageext .png -width 400 -height 400 -view 1 -od3 -depthext .depth.png -cleartrain -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown3DOD1 -imageext .png -width 400 -height 400 -view 2 -od3 -depthext .depth.png -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 1 -object unknown3DOD2 -imageext .png -width 400 -height 400 -view 1 -od3 -depthext .depth.png -dbfolder "/home/systemusername/source/ORfsdatabase"
	/home/systemusername/bin/OpenATOR.exe -exefolder '/home/systemusername/bin' -outputfolder '/home/systemusername/tmp' -inputfolder '/home/systemusername/folderwithinputfiles' -sqlipaddress localhost -sqlusername MYSQLUSERNAME -sqlpassword MYSQLPASSWORD -trainortest 0 -object house3DOD2 -imageext .png -width 400 -height 400 -od3 -depthext .depth.png -dbfolder "/home/systemusername/source/ORfsdatabase"




Formal Usage 
=================================

	Usage:  OpenATOR.exe [options]
	
	where options are any of the following
	
	-trainortest [int]     : 0; input data is compared with current trained database, 1; data is added to database, 2; data is both added and compared
	-object [string]       : input object name (def: object)
	-imageext [string]     : input image extension name (def: .png) [all standard image formats]
	-width [int]           : image width in pixels (def: 768)
	-height [int]          : image height in pixels (def: 576)
	-od3                   : use 3DOD instead of 2DOD
	-sqlipaddress [string] : ip address of MySQL Server (def: localhost)
	-sqlusername [string]  : username of MySQL Server BAI database
	-sqlpassword [string]  : password of MySQL Server BAI database
	-cleartrain            : clear train database
	-inputfolder [string]  : input directory name for input files (def: same as exe)
	-exefolder [string]    : exe directory name for executables; OpenATOR.exe and FD.exe (def: same as exe)
	-outputfolder [string] : output directory name for temporary and output files (def: same as exe)
	 single view options only
	 
	-view [int]            : input object view number (def: 0) [if > 0, must append ".viewX" to file name]
	 single view 3DOD options only
	 
	-depthext [string]     : input depth map extension name (def .depth24bit.png) {24bit image, with same width and height as input image, r*(2^16) + b*(2^8) + g}
	-vieweyex [float]      : viewport position of eye x (def: 20)
	-vieweyey [float]      : viewport position of eye y (def: 20)
	-vieweyez [float]      : viewport position of eye z (def: 20)
	-viewatx [float]       : viewport position of object x (def: 0)
	-viewaty [float]       : viewport position of object y (def: 0)
	-viewatz [float]       : viewport position of object z (def: 0)
	-viewupx [float]       : viewport vertical orientation of eye x (def: 0)
	-viewupy [float]       : viewport vertical orientation of eye y (def: 0)
	-viewupz [float]       : viewport vertical orientation of eye z (def: 100)
	-viewfocal [float]     : viewport focal distance (def: 4)
	-viewsizew [float]     : viewport width (def: 4)
	-viewsizeh [float]     : viewport height (def: 3)
	-scale [float]         : mapping between depthmap bits and pov (defines resolution and maximum depth range/coverage of depth map)
	 multi view options only
	 
	-multview [string]     : use multiview list [EXPERIMENTAL] (def: multViewList.txt) {3DOD every row; ObjectViewFileNameWithNoExtension|imageext|imageWidth|imageHeight|depthext|vieweyex|vieweyey|vieweyez|viewatx|viewaty|viewatz|viewupx|viewupy|viewupz|viewfocal|viewsizew|viewsizeh|scale. 2DOD every row; ObjectViewFileNameWithNoExtension|imageext|imageWidth|imageHeight|xoffset|yoffset}
	#ifdef OR_USE_DATABASE
	-dbfolder [string]     : file system database base folder path (def: /home/systemusername/source/ORfsdatabase)
	#endif	
	
	-version               : print version
	
	This program either adds an object (imaged from a particular viewpoint) to a BAI OR database, or finds the closest matching object already existent in the BAI OR database.

