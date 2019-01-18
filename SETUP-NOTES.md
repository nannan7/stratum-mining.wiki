## SETUP NOTES
**Verified with ubuntu 16.04**

**Patch to VIPSTARCOINd**
```
cd [VIPSTARCOIN_dir]/src/rpc
patch -u < [patch_dir]/VIPSTARCOINd_patch.diff
make
```
**install package**
```
apt-get install python-twisted-core
apt-get install python-setuptools python-pip python-twisted python-mysqldb python-dev python-setuptools python-memcache python-simplejson libmemcached-dev zlib1g-dev
apt-get install memcached
pip install Automat incremental constantly zope.interface cryptography pylibmc twisted ecdsa pyopenssl autobahn pycrypto base58
```
**install stratum-mining**
```
git clone https://github.com/nannan7/stratum-mining.git --recursive
cd stratum-mining/externals/stratum
python setup.py install
```
**edit config**
```
cd ../../conf
cp config_sample.py config.py
vi config.py
```
**update twisted**
```
cd ..
python -m pip install --upgrade git+https://github.com/twisted/twisted
```
**edit file**
```diff
vi /usr/local/lib/python2.7/dist-packages/stratum-0.2.13-py2.7.egg/stratum/websocket_transport.py
-from autobahn.websocket
+from autobahn.twisted.websocket
```
**run**
```
twistd -ny launcher.tac
```