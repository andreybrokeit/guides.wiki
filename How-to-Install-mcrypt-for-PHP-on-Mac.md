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
