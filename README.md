# Claude Code Skill: 雨课堂 PPT 爬取

一个 [Claude Code](https://claude.ai/code) skill，用于从雨课堂（yuketang.cn）课件页面爬取所有 PPT 幻灯片图片。

## 功能

- 自动打开雨课堂课件页面
- 滚动触发页码列表懒加载
- 提取所有 `.slide-item` 中的真实图片 URL（优先 `data-src`，过滤 base64 占位图）
- 按页码顺序下载为 `slide_01.jpg`、`slide_02.jpg` ……
- 验证下载完整性

## 前置条件

本 skill **依赖 Kimi WebBridge** 来控制真实浏览器：

1. 安装 Kimi WebBridge 浏览器扩展和本地 daemon：
   https://kimi.com/features/webbridge
2. 确认 daemon 正常运行：
   ```bash
   ~/.kimi-webbridge/bin/kimi-webbridge status
   ```
   应返回 `running: true` 和 `extension_connected: true`。

## 安装

将本仓库克隆到 Claude Code skills 目录：

```bash
git clone https://github.com/yourname/claude-yuketang-ppt-skill.git \
  ~/.claude/skills/yuketang-ppt
```

或者手动复制 `CLAUDE.md` 到 `~/.claude/skills/yuketang-ppt/CLAUDE.md`。

## 使用

在 Claude Code 中，直接描述你的需求即可，例如：

> 把 https://changjiang.yuketang.cn/m/v2/lesson/student/1690894775362312448/presentation/1690894885236314112 的雨课堂 PPT 爬到 /home/lewis/edu/exp1_guide

Claude 会自动匹配本 skill 并执行：

1. 检查 Kimi WebBridge 状态
2. 用真实浏览器打开课件页面
3. 滚动页码列表触发懒加载
4. 提取所有幻灯片图片 URL
5. 下载并按顺序命名到目标目录

## 文件结构

```
.
├── CLAUDE.md      # Claude Code skill 主体说明
├── README.md      # 本文件
└── LICENSE        # MIT 许可证
```

## 免责声明

- 本工具仅用于**个人学习、备份和整理资料**。
- 请遵守雨课堂用户协议和相关版权法规，**不要传播或商用爬取的教学内容**。
- 本 skill 与雨课堂、Kimi/Moonshot、Anthropic 均无官方关联。

## License

MIT
