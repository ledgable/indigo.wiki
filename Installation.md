# Installation Instructions

To install the service, a number of features must be installed. Note that this service requires Python 3.x (preferable 3.6.2 or higher)

## Ubuntu (16.x or 18.x)

Update APT and associated packages

`apt-update`

Install dependancies for service requirements

If installing under Ubuntu 18.x

You will probably need to edit the package information (if a new install)

`sudo nano /etc/apt/sources.list`

Edit the file to include the word "universe" such that you see the following

`deb http://archive.ubuntu.com/ubuntu bionic main universe`

`deb http://archive.ubuntu.com/ubuntu bionic-security main universe`

`deb http://archive.ubuntu.com/ubuntu bionic-updates main universe`

Then

`apt-get install build-essential libssl-dev libffi-dev python3-dev libjpeg-dev libfreetype6 libfreetype6-dev zlib1g-dev python3-pip git python-netifaces swig`


Update Python3 to the latest version

`apt-get upgrade python3`

Update PIP3 (Python Package Installer)

`pip3 install --upgrade pip`

Install Python dependancies for the service

`pip3 install Pillow pytz pyopenssl pymysql pysocks twilio twisted gitdb gitpython image pyasn1 netifaces netaddr certifi numpy olefile typing web3 requests[security] service-identity`

Install M2Crypto library for certificate signing (required for other services) and specific SSL capabilities

`pip3 install git+https://gitlab.com/m2crypto/m2crypto.git`

The installation of m2crypto might result in the raise on an warning regarding service-identity. This is a result of a dependency failure; forcing a reinstall will resolve this issue

`pip3 install service_identity --force --upgrade`

## Windows

As a prerequisite, you require the Visual Studio tools from Microsoft as an application (cl.exe) is required to install the base requirements)

Goto http://www.visualstudio.com/visual-cpp-build-tools to download the tools required

Then

Run the 'Developer Command Prompt for Visual Studio' in Administration mode - This is done by right clicking on the icon and then more -> run as admin

Then

Update pip to use the latest version of the codebase

`python -m pip install --upgrade pip`

Then install the dependancies

`pip3 install Pillow pytz pyopenssl pymysql pysocks twilio twisted[windows_platform] gitdb gitpython image pyasn1 netifaces netaddr certifi numpy olefile typing web3 requests[security] service-identity`

Then install m2Crypt

`pip3 install git+https://gitlab.com/m2crypto/m2crypto.git`

## MacOS

`pip3 install --upgrade pip`

Install BREW for openssl, swig and leveldb functionality

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

`Brew install openssl`

`Brew install swig`

`Brew install leveldb`

Using brew, the m2crypto library requires to be linked to the openssl library - the following code ensures this occurs 

`env LDFLAGS="-L$(brew --prefix openssl)/lib" \
CFLAGS="-I$(brew --prefix openssl)/include" \
SWIG_FEATURES="-cpperraswarn -includeall -I$(brew --prefix openssl)/include" \
pip3 install git+https://gitlab.com/m2crypto/m2crypto.git`

(Please note this is all on one line!)

`pip3 install Pillow pytz pyopenssl pymysql pysocks twilio twisted gitdb gitpython image pyasn1 netifaces netaddr certifi numpy olefile typing web3 requests[security] service-identity`

The installation of m2crypto might result in the raise on an warning regarding service-identity. This is a result of a dependency failure; forcing a reinstall will resolve this issue

`pip3 install service_identity --force --upgrade`