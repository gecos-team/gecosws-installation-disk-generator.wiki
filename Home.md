# Generating a GECOS installation disk

GECOS installation disk is part of the GECOS platform. This disk includes a basic operative system and is installed in workstations which are connected and managed from the Control Center.

To generate your own customized versions of this installation disk you will need to:

1. [Install the generation system](Install the generation system)
2. [Build your own packages](Build your own packages)
3. [Generate the disk](Generate the disk)



# Installing the generation system

Follow these steps to deploy a machine that:

* Creates packages for your distribution from source code in GitHub
* Builds installation disks with a Linux system, like GECOS v2.

## Steps:

* Install a fresh minimal Debian 7 (wheezie) 64bits and configure networking properly (this server needs Internet access and your workstation will need web access to this server as well)

* Install these packages from official repositories: 

```
apt-get update
apt-get install buildbot live-build git pbuilder cowbuilder cdbs python-all-dev python-yaml
```
 
* Download and install a debootstrap package that includes a base for the distribution we want to generate (ubuntu-trusty)

    Search http://archive.ubuntu.com/ubuntu/pool/main/d/debootstrap/

```
    wget http://archive.ubuntu.com/ubuntu/pool/main/d/debootstrap/debootstrap_1.0.72ubuntu1_all.deb (example)
    dpkg -i debootstrap_1.0.72ubuntu1_all.deb (example)
```

* Download configuration from GitHub repository (19Mb):
  (download the zip file or clone the repository)

```
    wget https://github.com/gecos-team/gecosws-installation-disk-generator/archive/master.zip
    unzip master.zip
    cd gecosws-installation-disk-generator-master/config
```

* Copy unzipped files to /etc/

```
    cp etc/apt/sources.list.d/* /etc/apt/sources.list.d
    cp etc/apt/trusted.gpg.d/* /etc/apt/trusted.gpg.d
    cp etc/freight* /etc/
    cp etc/sudoers /etc/
```

* Install freight

```
    apt-get update
    apt-get install freight
```

* Copy gcs files to /etc and /usr

```
    cp -r etc/gcs /etc/
    cp -r usr/share/gcs /usr/share/
    cp usr/bin/* /usr/bin/
```

* Copy keyring files to /usr/share

```
    cp usr/share/keyrings/* /usr/share/keyrings/
```
* Copy git scripts to /usr/share

```
    cp usr/local/bin/* /usr/local/bin/
```

* Create a new user "gensys"

```
    adduser gensys --home /var/gensys
```

* Copy some unzipped files to /var/gensys/

```
    cp var/gensys/* /var/gensys/
```

* Generate cowbuilder files
    
```
   cowbuilder --create --distribution trusty --components "main universe" --basepath /var/gensys/cowbuilder/base-trusty.cow --mirror http://v2.gecos.guadalinex.org/ubuntu --debootstrapopts --keyring=/usr/share/keyrings/ubuntu-archive-keyring.gpg
```

* Login as "gensys" user

* Generate gpg keys
  
```
  gpg --gen-key
```
  
  store the password in /var/gensys/gpg_passphrase

* Test!

```
    ./testsys/start
```

Got errors? Probably you need to change ownership to "gensys" in every file under /var/gensys

* Open http://YOURSERVER:8010 in your browser


