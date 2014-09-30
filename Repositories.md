# Savant Artifact Repositories

Savant's dependency management system uses repositories to download the artifacts a project depends on. These repositories are usually HTTP web servers.

In most commercial environments, project's will use 2 different repositories:

1. A public repository for all of the open source artifacts
2. A internal repository for all of the companies artifacts

Company artifacts are usually IP and therefore most companies put these artifacts into a secure HTTP server that only their employees have access to.


## Inversoft's Public Repository

Inversoft provides a free Savant repository for you to use. This repository is not like Maven Central in that it only contains the open source libraries and frameworks that Inversoft has added. If you want to help grow this repository, contact Brian Pontarelli at (brian@inversoft.com).

The URL for the Inversoft repository is: http://savant.inversoft.org


## Build your Own Repository

You can build your own repository to use with Savant. The way that the Inversoft repository is setup is via Apache and SubVersion. Using SubVersion has a lot of advantages over SCP or Git. The main advantages are:

* Artifacts are backed up and new repositories can be created quickly from the SubVersion repository. If something happens to the server or the directory that stores your Savant repository, it can be recreated from the SubVersion repository.
* SubVersion allows for single files to be added to a repository without the need to checkout the entire repository. When you release a project, this allows your project artifacts to be publish to the SubVersion repository quickly.

Here is how to setup a custom repository using these two systems.

### Install Apache

Install Apache on your repository server. Usually Apache comes with or is available on most Linux servers. If you are running Ubuntu, you can install Apache like this:

```
$ sudo apt-get install apache2
```

### Configure Apache

Determine the domain name you will want to use for you repository and configure Apache to respond to that domain name. You will also need to create a directory that will host the Savant repository that Apache will be serving. You can put this directory anywhere on the server you want, but a good place is **/var/savant/repository**. Therefore, you will need to create this directory.

Usually, Apache requires site files be created in the **/etc/apache2/sites-available** directory. Here is an example of the Apache configuration file **/etc/apache2/sites-available/savant.mycompany.com.conf**:

```
```

Finally, enable your new Apache site like this:

```
$ sudo a2ensite savant.mycompany.com
```

### Install SubVersion

Install SubVersion on your repository server and configure it to work through Apache using webdav like this:

```
$ sudo apt-get install subversion
$ sudo apt-get install libapache-webdav
$ sudo apt-get install libapache-subversion
```

### Initialize SubVersion

Create a SubVersion repository that will hold your Savant repository. You can place this anywhere on the server that you want. A good spot is usually **/var/svn**. To setup a SubVersion repository execute this command:

```
$ sudo svnadmin create /var/svn/repository
```

### Configure SubVersion

Next, determine the domain name that SubVersion will be available on via HTTP and create an Apache configuration file for SubVersion in a file named after you domain name, like **/etc/apache2/sites-available/svn.mycompany.com.conf**. Finally, edit the file and configure SubVersion. Here is an example SubVersion configuration file:

```
```

### SubVersion Hook

Finally, you will need to add a SubVersion hook to your SubVersion repository. This will tell SubVersion to update a working copy each time a commit is made. This is how the files in the SubVersion repository end up in the Savant repository directory. Here is an example **post-commit** hook file that you need to put in the **/var/svn/repository/hooks/post-commit** file.

```
#!/bin/bash

svn up /var/savant/repository
```

### Start it all up

Finally, you need to start everything up by restarting Apache. Execute this command to restart Apache

```
$ sudo service apache2 restart
```