Code can be built as follows:

Start by setting the GLOBUS_LOCATION environment variable to the location of your Globus Toolkit installation (typically /usr). Globus Toolkit can be installed from [here](http://toolkit.globus.org/toolkit/). Also, make sure you have the latest pig-config installed.

### CentOS 6 example:

`curl -O http://pkgconfig.freedesktop.org/releases/pkg-config-0.29.tar.gz`

`tar xf pkg-config-0.29.tar.gz; cd pkg-config-0.29`

`make`

`sudo make install`

`export GLOBUS_LOCATION=/usr`

`make -f Makefile.in distprep`

`./configure --prefix=$HOME/gsi-openssh --with-globus-flavor=gcc64dbg --with-pam --with-nerscmod --with-tcp-wrappers`

Note:

`adjust --prefix value in the above as appropriate`

Then:

`make install`

Simple test:

`myproxy-logon -s tfca.ncsa.illinois.edu; `
`cd <prefix-dir>/bin; `
`./gsissh -vvv xd-login.opensciencegrid.org`