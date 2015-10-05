# simpleSAMLphp installation & configuration


## Download and install simpleSAMLphp
The latest stable release of simpleSAMLphp can be found at https://simplesamlphp.org/download.

Go to the directory where you want to install simpleSAMLphp, and extract the archive file you just downloaded:

    cd /opt/share
    tar zxvf simplesamlphp-1.x.y.tar.gz
    mv simplesamlphp-1.x.y simplesamlphp

Alternatively, you can checkout the simpleSAMLphp source code from GitHub. The official repo can be found at [simplesamlphp/simplesamlphp](https://github.com/simplesamlphp/simplesamlphp); a fork by GRNET is also available at [grnet/simplesamlphp](https://github.com/grnet/simplesamlphp). 
The following additional steps are required for finalising the installation from source code:

* Download Composer installer from https://getcomposer.org/installer
* Install Composer with `php -f /path/to/installer -- --install-dir=/opt/share/simplesamlphp`
* Run Composer with `php /opt/share/simplesamlphp/composer.phar install --no-dev --prefer-dist -o -d /opt/share/simplesamlphp`
* Create required dirs under `/opt/share/simplesamlphp`:
    * `config`
    * `metadata`
    * `cert`
    * `log`

## Configure Apache HTTP server
Examples below assume that simpleSAMLphp has been installed in `/opt/share/simplesamlphp`.

The only subdirectory of simpleSAMLphp that needs to be accessible from the web is `www`. There are several ways of making simpleSAMLphp accessible depending on the Apache web server configuration. For example, the following lines can be added to the virtual hosts where you want to run simpleSAMLphp. 

    Alias /ssp /opt/share/simplesamlphp/www

    <Directory /opt/share/simplesamlphp/www/>
        #Order allow,deny
        #Allow from all
        # Apache 2.4-style:
        Require all granted
    </Directory>

Note the Alias directive, which gives control to simpleSAMLphp for all URLs matching http(s)://service.example.com/ssp/*. simpleSAMLphp makes several SAML interfaces available on the web; all of them are included in the `www` subdirectory of your simpleSAMLphp installation. You can name the alias whatever you want, but the name must be specified in the `config.php` file of simpleSAMLphp as shown below:

    $config = array (
        [...]
        'baseurlpath'                   => 'ssp/',
    