# Installation & configuration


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

### Basic simpleSAMLphp configuration: `config.php`

##### Set an administrator password

This is needed to access some of the pages in your simpleSAMLphp installation web interface.

    'auth.adminpassword'        => 'SUPER_SECRET',

Alternatively, hashed passwords can be used here (recommended):

```
/opt/share/simplesamlphp# ./bin/pwgen.php 
Enter password: SUPER_SECRET
The following hashing algorithms are available:
md2          md4          md5          sha1         sha224       sha256       
sha384       sha512       ripemd128    ripemd160    ripemd256    ripemd320    
whirlpool    tiger128,3   tiger160,3   tiger192,3   tiger128,4   tiger160,4   
tiger192,4   snefru       snefru256    gost         gost-crypto  adler32      
crc32        crc32b       fnv132       fnv1a32      fnv164       fnv1a64      
joaat        haval128,3   haval160,3   haval192,3   haval224,3   haval256,3   
haval128,4   haval160,4   haval192,4   haval224,4   haval256,4   haval128,5   
haval160,5   haval192,5   haval224,5   haval256,5   

Which one do you want? [sha256] 
Do you want to use a salt? (yes/no) [yes] 

  {SSHA256}y1mj3xsZ4/+LoQyPNVJzXUFfBcLHfwcHx1xxltxeQ1C5MeyEX/RxWA==

'auth.adminpassword'        => '{SSHA256}y1mj3xsZ4/+LoQyPNVJzXUFfB3LHfwcHx1xxltxeQ1C5MeyEX/RxWA==',
```

##### Set a secret salt

This should be a random string. Some parts of the simpleSAMLphp needs this salt to generate cryptographically secure hashes. SimpleSAMLphp will give an error if the salt is not changed from the default value. The command below can generate a random string:

    tr -c -d '0123456789abcdefghijklmnopqrstuvwxyz' </dev/urandom | dd bs=32 count=1 2>/dev/null;echo

Here is an example of the config option:

    'secretsalt' => 'RANDOM_STRING',

##### Set technical contact information

This information will be available in the generated metadata. The e-mail address will also be used for receiving error reports sent automatically by simpleSAMLphp. Here is an example:

    'technicalcontact_name'     => 'Bob the Builder',
    'technicalcontact_email'    => 'bob.builder@example.com',

##### Set the timezone

    'timezone' => 'Europe/Athens',

or, set it to `null` to let simpleSAMLphp figure it out based on the server configuration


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
    
### Check simpleSAMLphp installation page
After installing simpleSAMLphp following the steps above, you can access the homepage of your installation at the following location, which contains some information and a few links to the test services:

https://www.example.org/ssp/

