Welcome to the msktutil wiki!

#Compiling
Compiling on Fedora and Centos/Redhat
You need this packages to compile msktutil:
autoconf
krb5-devel
openldap-devel
cyrus-sasl-devel
gcc-c++
Compiling on FreeBSD
You need this packages to compile msktutil:
autoconf
heimdal
openldap-sasl-client
cyrus-sasl-gssapi
Optional: udns
gmake for FreeBSD 9
% CXXFLAGS=-I/usr/local/include LDFLAGS=-L/usr/local/lib ./configure
% gmake
% sudo gmake install
On other Unix systems you will need to supply your own Kerberos, Cyrus Sasl, and OpenLDAP Infrastructure.
The wiki uses Markdown syntax.