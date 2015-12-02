Code can be built as follows:

Start by setting the GLOBUS_LOCATION environment variable to the location of your Globus Toolkit installation (typically /usr). Globus Toolkit can be installed from [here](http://toolkit.globus.org/toolkit/). Also, make sure you have the latest pkg-config installed as Globus Toolkit 6 requires pkg-config 0.28 or later.

### CentOS 6 example:

1. Install latest pig-config

`curl -O http://pkgconfig.freedesktop.org/releases/pkg-config-0.29.tar.gz`

`tar xf pkg-config-0.29.tar.gz; cd pkg-config-0.29; ./configure`

NOTE: If the configure command fails, you may need to supply `--with-internal-glib` to the configure command. 

`make`

`sudo make install`

2. Make GSI-OpenSSH

`export GLOBUS_LOCATION=/usr`

`make -f Makefile.in distprep`

`./configure --prefix=$HOME/gsi-openssh --with-globus-flavor=gcc64dbg --with-pam --with-nerscmod --with-tcp-wrappers`

NOTE: adjust `--prefix` value in the above as appropriate

Then:

`make install`

3. Simple test:

`myproxy-logon -s tfca.ncsa.illinois.edu; `
`cd <prefix-dir>/bin; `
`./gsissh -vvv xd-login.opensciencegrid.org`