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
This section applies to [1.1 Install IIS](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-1-install-iis-and-php#11-install-iis) in the Microsoft document. At this point it will tell you to try and use the Web PI. You'll want to ignore this part because if you do, you'll quickly discover that it doesn't work. You'll have to use the manual steps but don't worry, they aren't bad at all.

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

### 2. Install PHP [1.3. Download and Install PHP Manually](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-1-install-iis-and-php#13-download-and-install-php-manually)
    
* PHP 7.1 - VC14 x64 Non Thread Safe version [Download 7.1 here](https://windows.php.net/downloads/releases/php-7.1.16-nts-Win32-VC14-x64.zip)
    
* PHP 7.2 - VC15 x64 Non Thread Safe version [Download 7.2 here](https://windows.php.net/downloads/releases/php-7.2.4-nts-Win32-VC15-x64.zip)

    *For the 32bit (x86) version please visit the site at https://windows.php.net/download

It should be noted that we did not install or use WinCache. Use it at your own risk.

1. Extract all files in the PHP .zip package to a folder of your choice, for example `C:\PHP\`.
2. Extract the WinCache .zip package to the PHP extensions folder (\ext), for example `C:\PHP\ext`. The WinCache .zip package contains one file (Php_wincache.dll).
3. Open Control Panel, click System and Security, click System, and then click Advanced system settings.
4. In the System Properties window, select the Advanced tab, and then click Environment Variables.
5. Under System variables, select Path, and then click Edit.
6. Add the path to your PHP installation folder to the end of the Variable value, for example `;C:\PHP`. Click OK.

### 3. Database
At this point you'll need to run the Microsoft Access installer for your respective Access version. Office 365 often comes with a version of Microsoft Access. Below are the version we've tested and were able to make work.

- Microsoft Access 2013(x64)

- Microsoft Access 2016(x64)
   - AccessDatabaseEngine_X64.exe - must be installed if installing version 2016
          [ADE_x64 Download](https://www.microsoft.com/en-us/download/details.aspx?id=54920)

## Configuration
Once all of the above are installed there is a fair amount of configuration that will need to be done with each component.

### 1. Configure IIS [1.3. Download and Install PHP Manually](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-1-install-iis-and-php#13-download-and-install-php-manually)

7. Open IIS Manager, select the hostname of your computer in the Connections panel, and then double-click Handler Mappings. ![Handler Mappings Icon](https://www.webdavsystem.com/media/1184/webservertroothandlermappings.png)
8. In the Action panel, click Add Module Mapping.
9. In Request path, type *.php.
10. From the Module menu, select FastCgiModule. ![FastCgiModule](https://support.plesk.com/hc/article_attachments/360002967033/mceclip1.png)
11. In the Executable box, type the full path to Php-cgi.exe, for example `C:\PHP\Php-cgi.exe`.
12. In Name, type a name for the module mapping, for example FastCGI.
13. Click OK.
14. Select the hostname of your computer in the Connections panel, and double-click Default Document.
15. In the Action panel, click Add. Type Index.php in the Name box, and then click OK.
16. Click Add again. Type Default.php in the Name box, and then click OK.

### 2. Configure PHP.ini file

- odbc.allow_persistent = On
- odbc.check_persistent = On
- odbc.max_persistent = -1
- odbc.max_links = -1
- odbc.defaultlrl = 4096
- odbc.defaultbinmode = 1
 
### 3. Setup ODBC connection in Microsoft Windows
 

### 4. Create the users table in Access DB.

