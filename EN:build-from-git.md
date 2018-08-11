To build the Release code:

cd /your/tine20/dir

vendor/bin/phing

After you build Tine2.0 to release code you must add the following to your config.inc.php file:

,

  'buildtype' => 'RELEASE'

,

If you want to work in the webpack development environment again just change it to: 

,

  'buildtype' => 'DEVELOPMENT'

,


