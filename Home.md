### Install support for d3
`install.packages('d3Network')`

### Installation for macOS from source package

1. Open a Terminal and run the following command to install xcode: 
> sudo xcode-select --install

2. Go to http://xquartz.macosforge.org/landing/, download and install XQuartz-2.7.7.dmg.

3. Go to https://www.macports.org/install.php, download and install macport (Install MacPorts for your version of OS X, e.g Sierra)

4. Open a Terminal and run the following commands:
> sudo port install pkgconfig

> sudo port install gtk2

5. Download and install the binary version of R.

6. If the above step is successful, launch R and install RQDA from within R:
> install.packages('RQDA', type='source')

7. If all steps are successful, then we can launch RQDA by the following R command:
> library(RQDA) 

### [Using RQDA for inductive qualitative analysis](http://www.obriain.com/primers/rqda.php)

### Errors and Bugs
["Fail to write to database"](https://github.com/Ronggui/RQDA/wiki/Note-on-%22Fail-to-write-to-database%22-|-RQDA)

