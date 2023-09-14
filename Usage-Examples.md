## Python

### API
See this wiki [API reference](https://github.com/JeffersonLab/myquery/wiki/API-Reference) for details.

### Current Server
Example using the public epicweb.jlab.org server and the history archiver deployment.  This services requires JLab username/password authentication if not on an internal JLab network.

**Internal Network Example**
```python
import requests
import pandas as pd

url = "https://epicsweb.jlab.org/myquery/interval?c=RBM09_DsRt_LE&b=2019-01-01&e=2019-03-03&l=&t=graphical&m=history&f=&v="
r = requests.get(url)

df = pd.DataFrame(r.json()['data'])
df.rename(columns={'d':'Date', 'v':'JWS_Humidity'}, inplace=True)
print(df)
```

**External Netowrk Example**
```python
import requests
import getpass
import pandas as pd

query_root = "https://epicsweb.jlab.org/myquery"
url = f"{query_root}/interval?c=RBM09_DsRt_LE&b=2019-01-01&e=2019-03-03&l=&t=graphical&m=history&f=&v="
# Create a session and login
jlab_username = input("Username: ")
jlab_password = getpass.getpass()
s = requests.Session()
r = s.post(query_root, data={'httpd_username': jlab_username, 'httpd_password': jlab_password})

# Optionally check for r.status_code == 200 to see if login worked.

# Make your queries from that session and process the data
r = s.get(url)
df = pd.DataFrame(r.json()['data'])
df.rename(columns={'d':'Date', 'v':'JWS_Humidity'}, inplace=True)
print(df)
```



### Deprecated Old Server
**THIS EXAMPLE SHOWS YOU HOW TO USE THE OUTDATED MYAWEB.ACC.JLAB.ORG SERVER.  THIS SERVER USED AN INTERNAL JLAB CERTIFICATE AND NEEDED SPECIAL HANDLING ON SOME SYSTEMS.**

The commonly used HTTP request module, requests, ships with an embedded certificate trust store and does not by default use the system trust store.  On Linux, this means that you must specify the path to the system trust store (a PEM file) as the value to the verify parameter.



```python
import requests
import pandas as pd

url = "https://myaweb.acc.jlab.org/myquery/interval?c=RBM09_DsRt_LE&b=2019-01-01&e=2019-03-03&l=&t=graphical&m=&f=&v="
r = requests.get(url, verify='/etc/pki/tls/cert.pem')  # <<< This references the RHEL System CA trust anchors explicitly


df = pd.DataFrame(r.json()['data'])
df.rename(columns={'d':'Date', 'v':'JWS_Humidity'}, inplace=True)
print(df)
```

Windows is more complicated since it's trust store is in the registry.  Base Python uses this system trust store database, and the responses module lets you pass your own SSL context.  This SSL context references Python's default certificate trust store and allows your response object to verify our internal certificate.

This is a modified example pulled from https://stackoverflow.com/questions/42981429/ssl-failure-on-windows-using-python-requests

```python
import requests
import pandas as pd
from requests.adapters import HTTPAdapter
from requests.packages.urllib3.util.ssl_ import create_urllib3_context

class SSLContextAdapter(HTTPAdapter):
    def init_poolmanager(self, *args, **kwargs):
        context = create_urllib3_context()
        kwargs['ssl_context'] = context
        context.load_default_certs() # this loads the OS defaults on Windows
        return super(SSLContextAdapter, self).init_poolmanager(*args, **kwargs)

s = requests.Session()
adapter = SSLContextAdapter()
url = "https://myaweb.acc.jlab.org/myquery/interval?c=RBM09_DsRt_LE&b=2019-01-01&e=2019-03-03&l=&t=graphical&m=&f=&v="
s.mount(url, adapter)
r = s.get(url)

df = pd.DataFrame(r.json()['data'])
df.rename(columns={'d':'Date', 'v':'JWS_Humidity'}, inplace=True)
print(df)
```