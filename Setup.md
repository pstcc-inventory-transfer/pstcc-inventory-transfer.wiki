## Preface
As stated in the project summary, Pellissippi State had an existing Microsoft Access database and wanted to keep it. Because of this we built our solution on the Microsoft Windows operating system and its Internet Information Services (IIS) to host our website. We then installed PHP 7.2.4 as our scripting language of choice.

## Installation
The versions listed below have been tested and verified. If you're using anything other than what is listed the results cannot be guaranteed. At any point you get stuck you can find step-by-step instructions on Microsoft's website at the following address: [Overview: Build a PHP Website on IIS](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/overview-build-a-php-website-on-iis) where they will walk you through everything from planning to installation and configuration. I'll try and link each section to the correct page within this document.

### 1. Operating system
    - Microsoft Windows Server 2012
    - Microsoft Windows Server 2012 R2
    - Microsoft Windows Server 2016 (Recommended)

*We built our dev platform on Server 2012 R2 but the PSCC server was built on Server 2016 and we've made it work on both.

### 1.a Microsoft Windows Roles and Features 
This section applies to [Configuring Step 1: Install IIS and PHP 1.1](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-1-install-iis-and-php) in the Microsoft document. At this point it will tell you to try and use the Web PI. You'll want to ignore this part because if you do, you'll quickly discover that it doesn't work. You'll have to use the manual steps but don't worry, they aren't bad at all.

As stated in the document, CGI is the only required role to be installed with PHP. I've included a couple other roles and features to install along with the 

- Roles:
    - Web Server IIS
        - IIS Management Console
        - CGI*
        - ODBC Logging
- Features:
    - .NET Framework 3.5 (includes 2.0 & 3.0)
    - .NET Framework 4.6

*Required.

### 2. Install PHP [Configuring Step 1: Install IIS and PHP 1.1](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-1-install-iis-and-php)
    
* PHP 7.1 - VC14 x64 Non Thread Safe version [Download 7.1 here](https://windows.php.net/downloads/releases/php-7.1.16-nts-Win32-VC14-x64.zip)
    
* PHP 7.2 - VC15 x64 Non Thread Safe version [Download 7.2 here](https://windows.php.net/downloads/releases/php-7.2.4-nts-Win32-VC15-x64.zip)

    *For the 32bit (x86) version please visit the site at https://windows.php.net/download



### 3. Database
    * Microsoft Access 2013(x64)

    * Microsoft Access 2016(x64)

        *AccessDatabaseEngine_X64.exe - must be installed if installing version 2016
          [ADE_x64 Download](https://www.microsoft.com/en-us/download/details.aspx?id=54920)

## Configuration
Once all of the above are installed there is a fair amount of configuration that will need to be done with each component.

### 1. Configure IIS
        * PHP configuration
        * HTTPS configuration - with certificate
### 2. Configure PHP.ini file
    **Turn ON (set)**
        * extension_dir = "C:\PHP\x64\ext"
        * fastcgi.impersonate = 1
        * upload_tmp_dir = C:\inetpub\logs\
        * extension=pdo_odbc
        * extension=php_odbc.dll
        * date.timezone = America/Eastern
        * odbc.allow_persistent = On
        * odbc.check_persistent = On
        * odbc.max_persistent = -1
        * odbc.max_links = -1
        * odbc.defaultlrl = 4096
        * odbc.defaultbinmode = 1
    **Turn OFF (;)**
        * cgi.force_redirect = 0
        * fastcgi.logging = 0
        
### 3. Setup ODBC connection in Microsoft Windows
 

### 4. Create the users table in Access DB.

