All scripts are tested under `python` shell.

## Upload Plugin Translations

```py
from app.utils.crowdin import Crowdin
from app.utils.redis import Redis
import json

r = Redis.create_client()
pm_str = r.hget(f'xlweb-fastapi|plugin-PluginDistD17-main', 'pluginmaster') or '{}'
pm = json.loads(pm_str)
c = Crowdin()
c.update_redis(pm)
c.upload_resources()
# manually build & download and put files under <root_path>/translations/
# ...
c.load_translations()
```

## Load Custom Plugin Repo

```py
from app.utils.tasks import regen_pluginmaster
rengen_pluginmaster(repo_url='<plugin_repo_url>')
```