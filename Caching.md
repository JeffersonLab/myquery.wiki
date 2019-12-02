Archiver data is generally a good candidate for caching since it generally does not change.   One particularly useful case for caching is on large processed data such as data that is downsampled and integrated.  A simple way to accomplish this is via Apache HTTPD mod_cache.   On version 2.2.x the configuration (in ssl.conf VirtualHost) might look like:   
```
CacheRoot "/var/cache/apache/"
CacheEnable disk /myquery
```
Make sure to setup a directory for the cache:   
```
cd /var/cache
mkdir apache
chown apache:apache apache
```