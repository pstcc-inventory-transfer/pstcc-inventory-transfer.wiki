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
- Roles:
    - Web Server IIS*
        - IIS Management Console
        - CGI**
        - ODBC Logging

*Add any additional roles you see fit. If you're building an SSL site you may want to add those feature as well.
**Required for a PHP installation.

- Features:
    - .NET Framework 3.5 (includes 2.0 & 3.0)
    - .NET Framework 4.6

### 2. Scripting Language
    * PHP 7.1 - VC14 x64 Non Thread Safe version [Download 7.1 here][Download 7.1 here](https://windows.php.net/downloads/releases/php-7.1.16-nts-Win32-VC14-x64.zip)
    or
    * PHP 7.2 - VC15 x64 Non Thread Safe version [Download 7.2 here]

For the 32bit (x86) version please visit the site at https://windows.php.net/download

### 3. Database
    * Microsoft Access 2013(x64)
    or
    * Microsoft Access 2016(x64)
        * AccessDatabaseEngine_X64.exe - must be installed if installing version 2016
          [ADE_x64 Download](https://www.microsoft.com/en-us/download/details.aspx?id=54920)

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


[Download 7.2 here](https://windows.php.net/downloads/releases/php-7.2.4-nts-Win32-VC15-x64.zip)