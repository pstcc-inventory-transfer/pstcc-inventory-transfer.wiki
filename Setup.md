## Preface
As stated in the project summary, Pellissippi State had an existing Microsoft Access database and wanted to keep it. Because of this we built our solution on the Microsoft Windows operating system and its Internet Information Services (IIS) to host our website. We then installed PHP 7.2.4 as our scripting language of choice.

## Installation
The versions listed below have been tested and verified. If you're using anything other than is listed the results cannot be guaranteed. 

### 1. Operating system
    * Microsoft Windows Server 2012
    or
    * Microsoft Windows Server 2012 R2
    or
    * Microsoft Windows Server 2016 (Recommended)

### 1.a Microsoft Windows Roles and Features
        * IIS - Including .NET 2.0 & 3.5, ODBC logging, CGI components for PHP

### 2. Scripting Language
    * PHP 7.1 - VC14 x64 Non Thread Safe version
    or
    * PHP 7.2 - VC15 x64 Non Thread Safe version

### 3. Database
    * Microsoft Access 2013(x64)
    or
    * Microsoft Access 2016(x64)
        * AccessDatabaseEngine_X64.exe - must be installed if installing version 2016

## Configuration
Once all of the above are installed there is a fair amount of configuration that will need to be done with each component.

### 1. Configure IIS
        * PHP configuration
        * HTTPS configuration - with certificate
### 2. Configure PHP.ini file
        * ODBC
        * 
### 3. Setup ODBC connection in Microsoft Windows

### 4. Create the users table in Access DB.