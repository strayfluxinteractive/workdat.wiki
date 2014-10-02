# Development Setup #

This explains how to the vagrant environment for development and some rails usage.

## Installation ##

Vagrant needs a virtual provider like Virtualbox.

### Vagrant installation ###

Download: [http://www.vagrantup.com/downloads.html](http://www.vagrantup.com/downloads.html)

1. Download Vagrant for your platform
2. Follow the default installation.

### Virtualbox ###

Download: [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

1. Download Virtualbox for your platform
2. Follow the installation wizard

## Vagrant usage ##

1. Clone the repository
2. Navigate to the source directory in a terminal
3. Open the virtualbox manager and leave it open in the background
Run the 'vagrant up' command to create
```
vagrant up
```
Use 'vagrant ssh' to automatically ssh into the new box and get a shell
```
vagrant ssh
```
Change directory to /vagrant and this will be the source for the project
```
cd /vagrant
```

### Rails setup ###

Install the gems (dependencies)
```
bundle install
```

Setup the database
```
rake db:migrate
```

Start the server
```
rails server
```

Access website from [http://localhost:3100](http://localhost:3100)