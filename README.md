# OpenDock Plugins

OpenDock 插件市场索引仓库。客户端通过读取 index.json 发现可用插件，下载安装到本地用户数据目录。

## 仓库地址

- GitHub：https://github.com/yedsn/OpenDockPlugins
- Gitee 铜像：https://gitee.com/hongxiaojian/open-dock-plugins

## 结构

`	ext
OpenDockPlugins/
  index.json              # 全量插件索引
  plugins/
    <plugin-id>/
      <version>/
        plugin.json
        plugin.ts
        ui/
        service/
  scripts/
    validate.py           # PR 校验脚本
  README.md
`

## 插件列表

| ID | 名称 | 版本 | 分类 | 说明 |
|----|------|------|------|------|
| external-demo | External Demo | 0.1.0 | demo | 外置插件动态发现、安装、停用和删除流程演示 |
| tool-type-demo | Tool Type Demo | 0.1.0 | demo | 自定义打开工具类型、资源类型、表单字段和打开流程演示 |

## 提交新插件

1. Fork 本仓库
2. 在 plugins/<id>/<version>/ 下创建插件目录
3. 更新 index.json
4. 提交 PR，CI 自动校验
5. 维护者 Review 合并

## License

AGPL-3.0-or-later
