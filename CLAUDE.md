# 雨课堂 PPT 爬取

从雨课堂（yuketang.cn）课件页面爬取所有 PPT 幻灯片图片。

## 依赖

本 skill 基于 **Kimi WebBridge** 控制真实浏览器。使用前必须满足：

- Kimi WebBridge daemon 正在运行且浏览器扩展已连接：
  ```bash
  ~/.kimi-webbridge/bin/kimi-webbridge status
  ```
  应返回 `running: true` 和 `extension_connected: true`。
  若未运行，参考 Kimi WebBridge 文档启动。

## 使用方式

用户会提供一个雨课堂课件 URL，例如：

```
https://changjiang.yuketang.cn/m/v2/lesson/student/1690894775362312448/presentation/1690894885236314112
```

以及一个保存目录，例如 `exp1_guide`。

## 爬取流程

1. **打开页面**
   ```bash
   curl -s -X POST http://127.0.0.1:10086/command \
     -H 'Content-Type: application/json' \
     -d '{"action":"navigate","args":{"url":"<URL>","newTab":true,"group_title":"雨课堂PPT"},"session":"yuketang-ppt-<task>"}'
   ```

2. **等待页面加载**（约 3 秒），然后滚动页码列表触发懒加载，并提取所有 `.slide-item img` 的 `data-src` 或 `src`：
   ```javascript
   (() => {
     const list = document.querySelector('.slide-list');
     if (list) { list.scrollTop = list.scrollHeight; }
     document.querySelectorAll('.slide-item').forEach(el => el.scrollIntoView({ block: 'nearest' }));
     const items = [];
     document.querySelectorAll('.slide-item').forEach((el, i) => {
       const img = el.querySelector('img');
       const src = img ? (img.dataset.src || img.src) : null;
       items.push({ i, text: el.textContent.trim().slice(0, 10), src });
     });
     return JSON.stringify(items);
   })()
   ```

3. **过滤有效 URL**：跳过 `data:` 开头的 base64 占位图、空 src。

4. **下载图片**：按顺序命名为 `slide_01.jpg`、`slide_02.jpg`……保存到目标目录。
   ```bash
   curl -sL "<src>" -o <dir>/slide_NN.jpg
   ```

5. **验证**：确认目录中文件数量与提取到的有效 URL 数量一致，且无 0 字节文件。

## 关键注意事项

- 雨课堂页面使用懒加载，必须滚动 `.slide-list` 或每个 `.slide-item` 到视口，才能让 `img` 的真实 URL 写入 `data-src` / `src`。
- 优先取 `img.dataset.src`，回退到 `img.src`。`img.src` 可能是 1x1 透明 GIF 占位图。
- 图片 URL 中的 token 有时效性，提取后应尽快下载。
- 不同课件的 PPT 数量不一定相同，以实际提取到的 `.slide-item` 数量为准。

## 失败处理

- 如果 `.slide-item` 数量为 0，说明页面还没加载完，等待 2-3 秒后重试。
- 如果某些 slide 的 src 仍是 base64 占位图，对每个 `.slide-item` 单独调用 `scrollIntoView` 并等待图片懒加载完成。

## 示例调用

用户："把 https://... 的雨课堂 PPT 爬到 /home/lewis/edu/exp1_guide"

执行：
1. 检查 `~/.kimi-webbridge/bin/kimi-webbridge status`
2. navigate 到该 URL
3. evaluate 提取 slide items
4. mkdir -p `/home/lewis/edu/exp1_guide`
5. 按顺序下载所有图片
6. ls 目录确认数量
