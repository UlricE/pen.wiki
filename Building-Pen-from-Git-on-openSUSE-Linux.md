openSUSE 13.2

There is an old version of Pen in openSUSE:

    opensuse:~ # zypper info pen|grep Version
    Version: 0.18.0-20.1.2

That's not what we want, we want bleeding edge. Here's how:

    zypper install automake autoconf gcc make git
    mkdir Git
    cd Git
    git clone https://github.com/UlricE/pen.git
    cd pen
    aclocal
    automake --add-missing
    autoconf
    ./configure
    make
