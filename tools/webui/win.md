# AI WebUI

GUI untuk ollama

### pemakaian

```cmd
cd D:\ai_webui\

$env:DATA_DIR = "D:\ai_webui\folders\data"
$env:CACHE_DIR = "D:\ai_webui\folders\cache"
$env:STATIC_DIR = "D:\ai_webui\folders\static"

.\win_env\Scripts\activate

open-webui serve
```

### persiapan

```cmd
cd D:\ai_webui\

python -m venv win_env

pip install open-webui
pip install --upgrade open-webui
```
