Setup Verilator On Ubuntu
=========================

Install Dependencies:

``` bash
sudo apt-get install flex bison autoconf
```

This will create the dir in your home directory

``` bash
cd
git clone http://git.veripool.org/git/verilator
cd verilator
git checkout verilator_4_016
autoconf
./configure
make
make test
sudo make install
```

See Also
========

-   <https://www.veripool.org/projects/verilator/wiki/Installing>
