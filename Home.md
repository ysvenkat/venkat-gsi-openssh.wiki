Welcome to the [gsi-openssh](http://grid.ncsa.illinois.edu/ssh/) wiki on GitHub!

See [[Internals]] for implementation details.

There are also pages with **old** dev.globus.org / cilogon.cvs.sourceforge.net / GPT docs.

Trying to migrate from CVS to GitHub!!!

First step was forking from openssh/openssh-portable at V_7_0_P1 tag.

Next step was adding the GSI parts:

    git clone git@github.com:jbasney/gsi-openssh.git
    cd gsi-openssh/
    patch -Np1 < ~/openssh-7.0p1-gssapi.patch
    git commit -a -m "GSI patch OPENSSH_7_0P1_GSSAPI_20150812"
    git tag OPENSSH_7_0P1_GSSAPI_20150812
    git push origin
    git push origin OPENSSH_7_0P1_GSSAPI_20150812

Update to openssh-7.1p1:

    create pull request on github: https://github.com/ncsa/gsi-openssh/pull/5
    git checkout -b openssh-V_7_1 master
    git pull https://github.com/openssh/openssh-portable.git V_7_1
    # resolve conflict in version.h (and increment NCSA_VERSION)
    git add version.h
    # test
    make -f distprep Makefile.in 
    make -f Makefile.in distprep
    ./configure --prefix=$HOME/gsi-openssh --with-globus-flavor=gcc64dbg --with-pam
    make install
    myproxy-logon -s tfca.ncsa.illinois.edu
    ./ssh -vvv xd-login.opensciencegrid.org
    git commit
    git checkout master
    git merge --no-ff openssh-V_7_1
    git push origin master
    make release: https://github.com/ncsa/gsi-openssh/releases/tag/7.1p1-20150821
