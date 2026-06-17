# GitHub Pages 部署指南

将品牌感知地图部署到 GitHub Pages，不需要 Google Apps Script，只需 GitHub 账号。

---

## 前置准备

你仍然需要：
- 一个 **Google Form**（收集学生填写）
- 一个 **Google Sheet**（存储响应数据，格式与原有 Apps Script 相同）

但**不再需要** Deploy Web App，链接由 GitHub Pages 提供。

---

## 第一步：设置 Google Sheet 数据源

1. 用原有的 `Adient_Brand_Map_AppsScript.gs` 或 `Adient_Brand_Map_WebApp.gs` 初始化 Google Sheet。
   - 运行 `setupBrandSurvey()` 创建表单和 Sheet。
   - 手动运行一次 `updateBrandMap()` 确保 **Map Data** 标签页存在。

2. 在 Google Sheet 中，点击 **文件 > 共享 > 发布到网络**。

3. 在弹窗中：
   - 第一个下拉框选择：**Map Data**（这个标签页）
   - 第二个下拉框选择：**逗号分隔值 (.csv)**
   - 点击 **发布**，复制生成的 URL。

   URL 格式类似：
   ```
   https://docs.google.com/spreadsheets/d/XXXXXXXX/pub?gid=XXXXXX&single=true&output=csv
   ```

4. 同时复制你的 **Google Form 填写链接**（不是编辑链接），格式：
   ```
   https://docs.google.com/forms/d/e/XXXXXXXX/viewform
   ```

---

## 第二步：修改 HTML 配置

打开 `github-pages/index.html` 和 `github-pages/survey.html`，找到配置区域，填入上面的两个 URL：

```javascript
var SHEET_CSV_URL = 'https://docs.google.com/spreadsheets/d/.../pub?...&output=csv';
var FORM_URL      = 'https://docs.google.com/forms/d/e/.../viewform';
```

两个文件都需要填写，保持一致。

---

## 第三步：创建 GitHub 仓库并上传

1. 打开 [github.com](https://github.com)，登录账号。

2. 点击右上角 **+** > **New repository**：
   - 名称随意，如 `adient-brand-map`
   - 选 **Public**（GitHub Pages 免费版需要公开仓库）
   - 勾选 **Add a README file**
   - 点击 **Create repository**

3. 在仓库页面，点击 **Add file > Upload files**。

4. 上传 `github-pages/` 文件夹中的两个文件：
   - `index.html`
   - `survey.html`

5. 点击 **Commit changes**。

---

## 第四步：开启 GitHub Pages

1. 在仓库页面，点击 **Settings**（齿轮图标）。

2. 左侧菜单找到 **Pages**。

3. 在 **Source** 下拉框选择 **Deploy from a branch**。

4. Branch 选择 **main**，文件夹选择 **/ (root)**，点击 **Save**。

5. 等待约 1 分钟，页面顶部会出现绿色提示和链接：
   ```
   Your site is live at https://YOUR-USERNAME.github.io/adient-brand-map/
   ```

---

## 使用方式

| 链接 | 用途 |
|------|------|
| `https://YOUR-USERNAME.github.io/adient-brand-map/` | 老师投影用，实时感知地图 |
| `https://YOUR-USERNAME.github.io/adient-brand-map/survey.html` | 学生扫码填写，显示 QR 码 |

---

## 数据刷新说明

- 地图页面每 **30 秒**自动刷新一次，也可点击 **↻ Refresh now**。
- 学生页面的"Responses received"每 **15 秒**刷新一次。
- 数据来源是 Google Sheet 中 **Map Data** 标签页。
- 每次学生提交 Google Form 后，需要在 Google Sheet 运行一次 `updateBrandMap()` 更新数据（或保持原有的 `onFormSubmit` 触发器）。

---

## 常见问题

**Q: 图表显示"Could not load data"？**  
A: 检查 `SHEET_CSV_URL` 是否正确，确认 Google Sheet 已设为公开发布。

**Q: QR 码无法扫描？**  
A: 确认 `FORM_URL` 是 Google Form 的填写链接（`/viewform` 结尾），不是编辑链接。

**Q: 修改了 HTML 后网页没更新？**  
A: GitHub Pages 有约 1-2 分钟缓存延迟，稍等即可。
