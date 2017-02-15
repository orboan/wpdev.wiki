
### wpdev documentation
# wpdev: a bash script to automatically create and manage an ubiquitous wordpress development environment

#### wpdev uses three docker containers, thus it only works in systems with docker installed. The three docker containers used are:
* [orboan/dcsss-mariadb](https://github.com/orboan/dcsss-mariadb)
* [orboan/dcsss-httpd-wpdev](https://github.com/orboan/dcsss-httpd-wpdev)
* [kdelfour/cloud9-docker](https://github.com/kdelfour/cloud9-docker)

### Author: Oriol Boix Anfosso \<dev@orboan.com\>

## Usage:

wpdev [options] \<action\> [options]

where options are optional (all options have defaults) and action is mandatory.

### Actions:

run&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;creates and starts the three containers needed. This action allows options

start&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;starts the three containers (if stopped)

stop&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stops the three containers (if started)

rm&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;removes (destroys) the three containers whether they are running or stopped

restart&nbsp;&nbsp;&nbsp;restarts the three containers

### Options:

Options have effect with the action run. With other actions, options don't have any effects.

-d&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--domain&nbsp;&nbsp;\<value\>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set the domain name used to access the development environment. This should be set as the domain name used to access your host server where containers are running. Default is localhost

-p&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--password&nbsp;&nbsp;&nbsp;\<value\>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When ssh-ing or accessing the supervisor web UI you will need credentials. These credentials are: username is www , and password is the value you set with this option. Default is iaw

-r&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--mysql-root-password&nbsp;&nbsp;\<value\>&nbsp;Sets the password for the root user of mariadb. Default is mariadb

-b&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--mysql-db&nbsp;&nbsp;&nbsp;\<value\>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to name the mysql database wordpress will use. Default is wordpress

-u&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--mysql-user&nbsp;&nbsp;&nbsp;\<value\>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to name the mariadb user with privileges on to the wordpress database. Default is wpuser

-w&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--mysql-password&nbsp;&nbsp;&nbsp;\<value\>&nbsp;&nbsp;to set the password for the mariadb user specified with -u

-f&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--force-core-update&nbsp;&nbsp;&nbsp;(just the option, no values) by default wpdev does not substitute the core wordpress file from the latest created containers. This option makes the core wordpress update when creating new containers. Default is false (flag not set)

-s&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--secure&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (just the option, no values) this option changes the protocol used from http to https. Default is false (flag not set, which means the default protocol is http)

-n&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--clean-database&nbsp;(just the option, no values) to reset the mysql database. All db changes are lost, so be carefull. Default is false, so by default the db is preserved when containers are destroyed

### How this script works:

Before you begin make sure you have:
* docker installed in your system
* this script is saved in a directory included in the path, and with +x permissions

#### Steps

* First step is create a subdirectory in your server host under you home directory. For example /home/myuser/wp
* Second step is enter into this new directory /home/myuser/wp
* Next, execute: $> wpdev run -d mydomain.com
* A bunch of directories and files are created under your /home/myuser/wp directory
* Now you can access your wordpress development environment wit your Internet browser using:

 mydomain.com&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to access wordpress (add /wp-admin for the backend)

 mydomain.com:81&nbsp;&nbsp;&nbsp;&nbsp;to access the Cloud9 IDE to start developing

### Important: all changes (wordpress files and database files) are persisted in the host os. You are safe to remove the containers, the data won't be lost by this action (wpdev rm). You are adviced to provide your own means for backing up the data stored in your server.

### Examples:

`wpdev -d orboan.com run`

Creates and starts the three containers. Access to wordpress development environment through Internet browser at URL orboan.com


`wpdev stops`

Stops the three containers

`wpdev rm; wpdev -d orboan.com -f -n`

Destroys the three containers and recreates them updating the wordpress core files and cleaning the database. All plugin and theme files developed are preserved

## License
This script is licensed under the GPLv3