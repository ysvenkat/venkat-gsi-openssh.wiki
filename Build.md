Code can be built as follows:

`make -f Makefile.in distprep; `
`./configure --prefix=$HOME/gsi-openssh --with-globus-flavor=gcc64dbg --with-pam`
`[adjust --prefix value in the above as appropriate]`
`make install`

Simple test:

`myproxy-logon -s tfca.ncsa.illinois.edu; `
`cd <prefix-dir>/bin; `
`./gsissh -vvv xd-login.opensciencegrid.org`