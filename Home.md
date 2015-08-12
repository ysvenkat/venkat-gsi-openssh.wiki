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
