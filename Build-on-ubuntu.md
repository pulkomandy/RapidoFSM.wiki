How to build Rapido on Ubuntu
=============================

Install dependencies
--------------------

```
sudo apt-get install cmake libwxgtk2.8-dev
```

Get, build and install wxFoldbar (http://wxcode.sourceforge.net/showcomp.php?name=foldbar)

```
#Open the foldbar directory.

./configure --prefix=/usr && make && sudo make install
sudo ln -s /usr/lib/libwxcode_gtk2u_foldbar-2.8.so /usr/lib/libwx_gtk2u_foldbar-2.8.so
sudo ldconfig
sudo cp -r include/wx/foldbar/ /usr/include/wx-2.8/wx/foldbar/
```

On Ubutnu 10.10 amd64, I did this

```
./configure --prefix=/usr && make CPPFLAGS+=-fPIC && sudo make install
```

===Build Rapidofsm===
The following bit of script will download the source files and build Rapidofsm. It will create a "rapidofsm" directory in your home directory.

```
cd
git clone https://github.com/pulkomandy/rapidofsm.git rapidofsm
cd rapidofsm/
cmake -G "Unix Makefiles"
make
```