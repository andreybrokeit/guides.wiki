Recently I was working with Wordpress Syndication feature and needed to test it on localhost. As expected, it didn't work locally because some extensions were missing and I was unable to push posts to another server (staging in my case). Here are some hoops I had to jump in order to make it happen.

## Xcode

Get and Install Xcode. You will need it to compile PHP you about to download. [Xcode @Apple](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12).
Open Xcode's Preference Window and select Downloads. Install _Command Line Tools_.

![Xcode Command Tool Installation](https://raw2.github.com/andreybrokeit/guides/master/xcode-install-command-line-tools.png)

Now create a working folder to download all your libs and perform all the magic.

```
cd ~
mkdir mcrypt
cd mcrypt
```

Download libmcrypt 2.5.8 from [Sourceforge](http://sourceforge.net/projects/mcrypt/files/Libmcrypt/2.5.8/libmcrypt-2.5.8.tar.gz/download).

Also [download](http://php.net/releases/index.php) PHP of appropriate version. You can check your own PHP version by running `php -v` in terminal.

Move all those files into previously created folder mcrypt (or whatever name and location you gave it). Then unpack those files and remove archives itself. Name of files will depend on the version of PHP you downloaded.

```
cd ~/mcrypt
tar -zxvf libmcrypt-2.5.8.tar.gz libmcrypt
tar -zxvf php-5.2.26.tar.gz php
rm *.gz
```

## Set up libmcrypt

Go into libmcrypt folder. And make a shaman dance configure/make/install.

```
cd libmcrypt
./configure
make
sudo make install
```
See how magic unwraps in front of your eyes. Now it is time to move on to the next step.

## Set up mcrypt p.1
Go into your unpacked PHP folder. It could have version number attached to it if you decided to simply run tar and unpack it by default.

```
cd ../php/ext/mcrypt/
/usr/bin/phpize
```
You should get a result similar to this:

_Configuring for:_
_PHP Api Version: 20090626_
_Zend Module Api No: 20090626_
_Zend Extension Api No: 220090626_
_configure.in:3: warning: prefer named diversions_
_configure.in:3: warning: prefer named diversions_

If you get error that Autoconf is not found, you will need to fix it in the next step. Otherwise you are ready to configure it.

## Set up Autoconf (optional, in case of errors in the previous step)
If you received error "_Cannot find autoconf_" you will have to fix it in this step. If everything went smooth you can skip this step. And go straight to celebration and changing your PHP .ini file.

In order to install Autoconf you will need to download it first, unpack it, configure it and, you guessed it, install it.

```
cd ~/mcrypt
curl -O http://ftp.gnu.org/gnu/autoconf/autoconf-latest.tar.gz
tar xvfz autoconf-latest.tar.gz autoconf
cd autoconf/
./configure
make
sudo make install
```
Now you need to go back to **Set up mcrypt p.1** step and repeat it to make sure no errors were thrown at the end and Autoconf is found.

## Set up mcrypt p.2

Finally configure and install the extension:
```
cd ../php/ext/mcrypt/
./configure
make
sudo make install
```
The result should be similar to
_Installing shared extensions:     /usr/lib/php/extensions/no-debug-non-zts-20090626/_

## Enable PHP extension
Open _php.ini_ file located in _/etc_ folder.
If it doesn't exist you can copy and/or rename php.ini.default file into php.ini.

` sudo cp /etc/php.ini.default /etc/php.ini`

Add following line to the file.

`extension=mcrypt.so`

Exit editor and restart Apache server.

`sudo apachectl restart`
