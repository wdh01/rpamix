# rpamix

RPA 相关项目集合（Git submodules）。

## 包含仓库

- [`auto-console`](./auto-console) - AutoConsole：Prefect 图形化控制台（部署 flow / 启动 worker / 下发代码）
- [`rpadashboard`](./rpadashboard) - RPA Dashboard
- [`vlmagent`](./vlmagent) - VLM Agent

## 一键克隆（包含全部子仓库）

```bash
git clone --recurse-submodules https://github.com/wdh01/rpamix.git
```

如果克隆时忘了加 `--recurse-submodules`：

```bash
git submodule update --init --recursive
```

## 更新子仓库

```bash
git submodule update --remote --merge
```
