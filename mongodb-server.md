# first use

This is a one-time setup for an instance of a mongodb server and collection to fix this exception report: `RuntimeError: there is no version sentinel for the resource collection`

Run this command **after** `db = databroker.Broker.named(the_yaml_file)`:

```
from databroker.assets.utils import install_sentinels
install_sentinels(db.reg.config, version=1)
```