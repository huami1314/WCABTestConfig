# WCABTestConfig

WeChat ABTest 灰度配置文件。

## 使用方式

1. 在 WCCC 设置页 → 灰度配置 → 选择「远程」模式
2. 点击「同步远程配置」拉取最新配置
3. 重启微信生效

## 默认远程地址

```
https://github.com/huami1314/WCABTestConfig/releases/latest/download/ABTestConfig.json
```


## WCLab 功能清单

WCLab 的清单单独放在 `wclab` 这个 Release，和上面 WCCC 的配置分开，WCCC 发新版不影响它。App 每次启动自动同步：

```
https://github.com/huami1314/WCABTestConfig/releases/download/wclab/WCLabFeatures.json
```

- `categories`：分类，`id` / `title` / `symbol`（SF Symbols 名）
- `features`：功能，`category` 填分类 `id`；`keys` 是这个功能要写的全部键，开关时整组写入、整组还原
- 只写清单里列出的键，不碰其它实验

更新清单：`gh release upload wclab WCLabFeatures.json --clobber`
