

# pemakaian

```sh
source ./boot.sh
source venv/bin/activate

open-webui serve

# http://localhost:8080/
```


# inisiasi

```sh
python3 -m venv venv

touch ./boot.sh
chmod +x ./boot.sh

# boot/venv

# py v3.13+ bc
pip install --ignore-requires-python audioop-lts

pip install --ignore-requires-python open-webui
pip install --ignore-requires-python --upgrade open-webui
```

# `./boot.sh`

```sh
export DATA_DIR="${PWD}/data"
export CACHE_DIR="${PWD}/cache"
export STATIC_DIR="${PWD}/static"
```
