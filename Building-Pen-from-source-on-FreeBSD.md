FreeBSD 10.1

The first step is to bootstrap pkg, if it hasn't already been done:

    pkg

Just for fun, let's see what's already available:

    root@freebsd:~ # pkg search pen|grep ^pen-
    pen-0.18.0

But we don't want an obsolete version.

    pkg install gcc
    tar zxfv pen-0.25.1.tar.gz
    cd pen-0.25.1
    ./configure --with-poll --with-kqueue
    make

Testing:

    root@freebsd:~/Git/penloadbalancer-code # ./pen -dfU 53 192.168.11.10:53

    ulric@qvp2:~$ dig @freebsd +short siag.nu
    194.9.95.65
