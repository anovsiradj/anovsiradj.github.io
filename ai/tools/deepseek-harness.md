


```sh
# create
git clone --depth 1 --single-branch --no-tags --shallow-submodules https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness

# update
git pull --depth 1
git submodule update --init --recursive --depth 1
git gc --prune=now
```

```sh
pnpm install
pnpm run build
pnpm dsh web
```
