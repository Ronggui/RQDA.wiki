Problem: as Ubuntu 20.04 / r-base-core does not ship with the r-api library anymore, RQDA can't be installed natively. Related is the discussion ["Package was archived on CRAN #38"](https://github.com/Ronggui/RQDA/issues/38) and a [new fork of RQDA](https://github.com/JanMarvin/RQDA). The following notes show a workaround for running the original RQDA in Ubuntu 18.04 and optionally via a virtual machine on Ubuntu 20.04 LTS.

## Xubuntu / RStudio 1.3.1073 / RQDA 0.3-1 / RSQLite 2.2.0

## Xubuntu 20.04 (optional)

`sudo apt install virtualbox virtualbox-guest-additions-iso`

Install Xubuntu 18.04 in a virtual machine and install RQDA via the following commands.

## Xubuntu 18.04

`sudo apt install build-essential dkms linux-headers-$(uname -r)`

[Insert the VirtualBox Guest Additions](https://docs.oracle.com/cd/E36500_01/E36502/html/qs-guest-additions.html).

`sudo sh /media/user/VB*/VB*run`

`reboot`

`sudo apt install libcurl4-openssl-dev libssl-dev libxml2-dev r-cran-cairodevice r-cran-rgtk2`

Download the latest [RStudio Desktop](https://rstudio.com/products/rstudio/download/).

`sha256sum rstudio*deb`

`sudo dpkg -i rstudio*deb`

`sudo apt --fix-broken install`

Start RStudio and insert the following commands in the console:

`install.packages('https://cran.r-project.org/src/contrib/Archive/gWidgets/gWidgets_0.0-54.2.tar.gz', repos=NULL, type="source")`

`install.packages('https://cran.r-project.org/src/contrib/Archive/gWidgetsRGtk2/gWidgetsRGtk2_0.0-86.1.tar.gz', repos=NULL, type="source")`

`install.packages("devtools")`

`require(devtools)`

`devtools::install_github("Ronggui/RQDA")`

Do not upgrade the packages when asked! (use Option 3 - "None")

`library(RQDA)`
