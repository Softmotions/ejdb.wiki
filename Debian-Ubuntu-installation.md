**EJDB C library** can be installed as debian packages

**Packages:**
```
libtcejdb9 - Embedded JSON Database engine [runtime]
libtcejdb9-dbg - Embedded JSON Database engine [runtime]
libtcejdb9-dev - Embedded JSON Database engine [development]
python3-ejdb - EJDB Python3 binding
lua51-ejdb - EJDB Lua binding
```

**Ubuntu installation:**
```
sudo add-apt-repository ppa:adamansky/ejdb
sudo apt-get update
sudo apt-get install libtcejdb9 libtcejdb9-dev libtcejdb9-dbg
```

**NOTE**

I publish binary `.deb` packages only for Ubuntu **Quantal**. 
But you can fix it for `raring`:

```
sudo nano /etc/apt/sources.list.d/adamansky-ejdb-quantal.list
```

Then replace all `quantal` => `raring`:
```
deb http://ppa.launchpad.net/adamansky/ejdb/ubuntu quantal main
deb-src http://ppa.launchpad.net/adamansky/ejdb/ubuntu quantal main
```

then:
```
sudo apt-get update 
sudo apt-get install libtcejdb9-dev
```

### Your own debian packages
You can build custom debian packages for your debian based system by invoking 
```
make deb-packages
or
make deb-source-packages
```

### EJDB CLI
In order to use [EJDB CLI](https://github.com/Softmotions/ejdb/wiki/EJDB-Command-line-interface) or
[EJDB NodeJS binding](https://github.com/Softmotions/ejdb#nodejs-binding) you still have to install the `nodejs` and `npm` (https://launchpad.net/~chris-lea/+archive/node.js/)
```
npm install -g ejdb
```