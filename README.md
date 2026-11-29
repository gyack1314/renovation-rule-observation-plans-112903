# 改建规则表的反事实观察与变更试行

数据为合成场地。scopeEpoch 表明同一有效时段。cost 为观察分值，noiseProbe 只在闭场可取。与“无论其余事实怎样仍不能收窄结论”的检查相比，联合观察用结果中可能的开放状态辨别价值。 gate、north、side 仅涉及西区。处于不同 scopeEpoch 的观察不能合成当前核验；东区开放不得无故暂停。

资料目录 inputs 包含 site.decision、checks.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
