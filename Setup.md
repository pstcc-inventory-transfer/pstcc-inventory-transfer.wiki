# Preface
As stated in the project summary, Pellissippi State had an existing Microsoft Access database and wanted to keep it. Because of this we built our solution on the Microsoft Windows operating system and its Internet Information Services (IIS) to host our website. We then installed PHP 7.2.4 as our scripting language of choice.

# Installation
The versions listed below have been tested and verified. If you're using anything other than what is listed the results cannot be guaranteed. At any point you get stuck you can find step-by-step instructions on Microsoft's website at the following address: [Overview: Build a PHP Website on IIS](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/overview-build-a-php-website-on-iis) by Keith Newman and Robert McMurray, where they will walk you through everything from planning to installation and configuration. I'll try and link each section to the correct page within this document.

## 1. Operating system
- Microsoft Windows Server 2012
- Microsoft Windows Server 2012 R2
- Microsoft Windows Server 2016 (Recommended)

*We built our dev platform on Server 2012 R2 but the PSCC server was built on Server 2016 and we've made it work on both.

## 2.Microsoft Windows Roles and Features 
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

## 3. Install PHP - [1.3. Download and Install PHP Manually](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-1-install-iis-and-php#13-download-and-install-php-manually)
    
* PHP 7.1 - VC14 x64 Non Thread Safe version [Download 7.1 here](https://windows.php.net/downloads/releases/php-7.1.16-nts-Win32-VC14-x64.zip)
    
* PHP 7.2 - VC15 x64 Non Thread Safe version [Download 7.2 here](https://windows.php.net/downloads/releases/php-7.2.4-nts-Win32-VC15-x64.zip)

    *For the 32bit (x86) version please visit the site at https://windows.php.net/download

It should be noted that we did not install or use WinCache. Use it at your own risk.

1. Extract all files in the PHP .zip package to a folder of your choice, for example **`C:\PHP\`**.
2. ~~Extract the WinCache .zip package to the PHP extensions folder (\ext), for example **`C:\PHP\ext`**. The WinCache .zip package contains one file (Php_wincache.dll)~~. _(You won't use this)_
3. Open Control Panel, click System and Security, click System, and then click Advanced system settings.
4. In the System Properties window, select the Advanced tab, and then click Environment Variables.
5. Under System variables, select Path, and then click Edit.
6. Add the path to your PHP installation folder to the end of the Variable value, for example **`;C:\PHP`**. Click OK.

## 4. Database
At this point you'll need to run the Microsoft Access installer for your respective Access version. Office 365 often comes with a version of Microsoft Access. Below are the version we've tested and were able to make work.

- Microsoft Access 2013(x64)

- Microsoft Access 2016(x64)
   - AccessDatabaseEngine_X64.exe - must be installed if installing version 2016
          [ADE_x64 Download](https://www.microsoft.com/en-us/download/details.aspx?id=54920)

# Configuration
At this point all the applications you will need should be installed. However, there is a fair amount of configuration that will need to be done for each component.

## 1. Configure IIS - [1.3. Download and Install PHP Manually](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-1-install-iis-and-php#13-download-and-install-php-manually)

7. Open IIS Manager, select the hostname of your computer in the Connections panel, and then double-click **`Handler Mappings`**. ![Handler Mappings Icon](https://www.webdavsystem.com/media/1184/webservertroothandlermappings.png)
8. In the Action panel, click **`Add Module Mapping`**.
9. In Request path, type **`*.php`**.
10. From the Module menu, select FastCgiModule. ![FastCgiModule](https://support.plesk.com/hc/article_attachments/360002967033/mceclip1.png)
11. In the Executable box, type _the full path to **Php-cgi.exe**_, for example **`C:\PHP\Php-cgi.exe`**.
12. In Name, type a name for the module mapping, for example FastCGI.
13. Click OK.
14. Select the hostname of your computer in the Connections panel, and double-click **`Default Document`**.
15. In the Action panel, click Add. Type **Index.php** in the Name box, and then click OK.
16. Click Add again. Type **Default.php** in the Name box, and then click OK.

### Test your installation - [To test your PHP installation](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-1-install-iis-and-php#to-test-your-php-installation)
1. Open a text editor, for example Notepad, as Administrator.
2. In a new file, type the following text: **`<?php phpinfo(); ?>`**
3. Save the file as **`C:\inetpub\wwwroot\Phpinfo.php`**.
4. Open a browser and enter the following URL: `http://localhost/phpinfo.php`

A nicely formatted webpage is displayed showing the current PHP settings.

## 2. Configure PHP.ini file - [To configure ~~the WinCache~~ PHP extension](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-2-configure-php-settings#to-configure-the-wincache-php-extension)

1. In Windows Explorer, open your PHP installation folder, for example **`C:\PHP`**.

2. Choose either the php.ini - development or php.ini - production file, and rename it php.ini.

3. ~~In a text editor, open the php.ini file and added the following line at the end of the file: extension = php_wincache.dll.~~ (You won't need this step unless you're using WinCache). Instead you'll want to use this guide to configure your php.ini file. 

### [Required Settings](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/planning-step-2-plan-php-settings#required-settings)

- extension_dir = `<PATH TO EXTENSIONS>`
- extension = xxxxxx.dll
- log_errors = On
- error_log = <path_to_error_log_file>
- cgi.force_redirect = 0
- cgi.fix_pathinfo = 1
- fastcgi.impersonate = 1
- fastcgi.logging = 0

**ODBC specific settings for our application.**
- odbc.allow_persistent = On
- odbc.check_persistent = On
- odbc.max_persistent = -1
- odbc.max_links = -1
- odbc.defaultlrl = 4096
- odbc.defaultbinmode = 1
- extension=php_odbc.dll

[Optional Settings](https://docs.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/planning-step-2-plan-php-settings#optional-settings)
- max_execution_time = ##
- memory_limit = ###M
- display_errors = Off
- Mail functions

*You can navigate to and uncomment the setting or simply copy and past this list at the end of the file. Either way will have the same result.

4. Save and close the php.ini file.
5. Recycle the IIS Application Pools for PHP to pick up the configuration changes.

## 3. Setup ODBC connection in Microsoft Windows

_Before proceeding_, obtain and install the appropriate ODBC driver for the data source to which you want to connect. In our case it should be [AccessDatabaseEngine_X64.exe](https://github.com/pstcc-inventory-transfer/pstcc-inventory-transfer/wiki/Setup/_edit#4-database) which was installed in a previous step above.

`Note:  You must be a member of the Administrators group on your local machine in order to add or configure an ODBC data source.`

1. Click **Start**, and then click **Control Panel**.

2. In the Control Panel, double-click **Administrative Tools**.

3. In the Administrative Tools dialog box, double-click **ODBC Data Sources (64-bit)**.

4. The ODBC Data Source Administrator dialog box appears.

5. Click User ~~DSN~~, **System DSN**, ~~or File DSN~~, depending on the type of data source you want to add. For more information, see the section About ODBC data sources. _You want the System DSN for our install._

6. Click **Add**.

7. Select the driver that you want to use, and then click Finish or Next. _Microsoft Access Driver(*.mdb, *.accdb)_

8. The ODBC Microsoft Access Setup dialog box appears

    ![ODBC Microsoft Access Setup Dialog Box](https://success.scribesoft.com/servlet/rtaImage?eid=ka232000000PFTm&feoid=00N32000002xOxZ&refid=0EM320000001f6C)

9. The Data Source Name: **MUST** be `PPDB`

10. In the Database section Click **Select** and navigate to where the accdb database is located.

11. Click **OK**

12. Click **OK**

You're Done!

## Create new User tables in Access DB [Database page](https://github.com/pstcc-inventory-transfer/pstcc-inventory-transfer/wiki/Database-Table-Info#create-the-new-tblusers-table)
