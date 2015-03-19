**EJDB C library** can be installed as debian packages

**Packages:**

```
C library:
   ejdb - Embedded JSON Database engine [runtime]
   ejdb-dbg - Embedded JSON Database engine. The debugging symbols. [debug]

Bindings:
   lua51-ejdb - Lua binding for EJDB
```

**Ubuntu installation:**

```
sudo add-apt-repository ppa:adamansky/ejdb
sudo apt-get update
sudo apt-get install ejdb
```

**NOTE**

Debian packages published for ubuntu `utopic`. 

### Your own debian packages
You can build custom debian packages for your debian based system by invoking 

```sh
cd <ejdb source root>
mkdir ./build
cd ./build
cmake -DPACKAGE_DEB=ON -DCMAKE_BUILD_TYPE=Release ..
make
```

### EJDB CLI
In order to use [EJDB CLI](https://github.com/Softmotions/ejdb/wiki/EJDB-Command-line-interface) or
[EJDB NodeJS binding](https://github.com/Softmotions/ejdb-node) you still have to install the `nodejs` and `npm` (https://launchpad.net/~chris-lea/+archive/node.js/)

```
npm install -g ejdb
```