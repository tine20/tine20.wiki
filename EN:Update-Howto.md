General steps
-------------

### Backup

Before you start, always create a backup of your Tine20 files and your
database! Never start without a backup! See [[Backup and Restore|EN:Backup and Restore]] for
more information on this topic.

### Replacing the files

-   Download the latest version from <http://www.tine20.org/download/>
    and unpack it. If you use ActiveSync unpack it to the same folder.

-   Copy the config.inc.php & .htaccess from your working installation
    to the new folder.

-   If you have additional themes installed, you have to copy them also
    to the new folder.

-   Set file permissions (owner, rights, etc) to secure your
    installation. See the [[Install Howto|EN:Install Howto]] for more details.

-   Replace the folder with your old Tine20 version with the one
    containing the new one.

Updating the applications
-------------------------

Notice: During the update, users are not able to login.

There are two ways you can go for updating the application and database.
It\'s up to you, which one you prefer.

### Using the GUI

-   Open your browser, call your Tine setup page
    (http://your\_webserver/path\_to\_tine/setup.php) and login with the
    setup user account defined in your config.inc.php.

-   You will be automatically brought to the \'Application Manager\'.
    All applications that need to be updates are preselected by default.
    Just click to the \'update applications\' button. This process can
    take a while, depending on how many applications have to be updated
    and the amount of your data. After the update is done, setup
    automatically forwards to the login page.

### Using the CLI

-   The process for all applications that need to be updated can be
    started out of your Tine20 folder by running

`php setup.php --update`

### Update third party applications

Some of your installed applications might be out of date. Please check
the Download page or the third party repository for newer versions of
those applications.

Migration Path
--------------

As there are done breaking changes from time to time to the Tine 2.0
core or any applications, it is recommended (and supported) to only
update from a given major version (latest minor release) to the next one
(again the latest minor release). You can still find the tarball
downloads of the last minor releases of older version (not older than
2017) in our download area (see <https://wiki.tine20.org/Releases> or
<https://packages.tine20.org/source/>). Business Edition packages can be
found here: <https://packages.tine20.com/maintenance/source/>

So currently (October 2017) we have the following (possible) update path
(beginning 2013):

2013.03, 2013.10, 2014.09, 2014.11, 2015.07, 2015.11, 2016.03 -\>
2016.11 Business Edition

2013.03, 2013.10, 2014.09, 2014.11, 2015.07, 2015.11, 2016.03, 2016.11,
2016.09 -\> 2017.02 Community Edition

2017.02 -\> 2017.08 Community Edition

NOTE: there might be a problem with this update path: https://github.com/tine20/tine20/issues/7003
see https://github.com/tine20/tine20/issues/7003#issuecomment-466916819 for resolving this issue.

2017.08 -\> 2018.02 Community Edition

2018.02 -\> 2018.08 Community Edition

2018.08 -\> 2019.02 Community Edition

2019.02 -\> 2019.08 Community Edition

2019.08 -\> 2019.12 Community Edition

2019.12 -\> 2020.03 Community Edition

2020.03 -\> 2020.08 Community Edition

2020.08 -\> 2021.02 Community Edition

2018.08, 2018.11, 2019.02 -> 2019.11 Business Edition

2019.08, 2019.11, 2019.12, 2020.03 -> 2020.11 Business Edition (currently in Alpha)

2020.03, 2020.11, 2020.08, 2021.02 -> 2021.11 Business Edition (currently in Beta)

Another possible way (for example if you have a very old version) is to download/checkout the source (from the repo/release tag) and do the following:

* run "composer install" (see development setup for more information)
* run "php setup.php --update"


External links
--------------

-   <http://www.andysblog.de/updaten-von-tine-2-0> (german)
-   <http://www.andysblog.de/installation-von-tine-2-0-1-uberarbeit>


  [Backup and Restore]: Backup_and_Restore "wikilink"
  [Install HowTo]: Admins/Install_Howto "wikilink"