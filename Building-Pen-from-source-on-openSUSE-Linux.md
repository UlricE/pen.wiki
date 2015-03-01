openSUSE 13.2

There is an old version of Pen in openSUSE:

    opensuse:~ # zypper info pen|grep Version
    Version: 0.18.0-20.1.2

But we don't want an obsolete version.

    zypper install gcc
    tar zxfv pen-0.26.1.tar.gz
    cd pen-0.26.1
    ./configure
    make
    sudo make install