## SETUP NOTES

**Verified with ubuntu 16.04**

### install package
```
apt-get install python-twisted-core
apt-get install python-setuptools python-pip python-twisted python-mysqldb python-dev python-setuptools python-memcache python-simplejson libmemcached-dev zlib1g-dev
apt-get install memcached
pip install Automat incremental constantly zope.interface cryptography pylibmc twisted ecdsa pyopenssl autobahn pycrypto base58
```

```
git clone https://github.com/nannan7/stratum-mining.git --recursive
cd stratum-mining/externals/stratum
python setup.py install
```

```
cd ../../conf
cp config_sample.py config.py
vi config.py
```

```
cd ..
python -m pip install --upgrade git+https://github.com/twisted/twisted
twistd -ny launcher.tac
```