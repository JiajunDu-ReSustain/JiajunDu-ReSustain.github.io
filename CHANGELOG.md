# UI 调整历史记录

## 2026-11-18

### 1. 全站配色统一为藏青学术蓝
- **文件**: `styles.scss`
- **修改**: 清除紫色/摩卡/南瓜橙等 20 余个未使用的颜色变量，建立精简色板：主色藏青 `#1B3A5C`、链接学术蓝 `#2E5F8A`（悬停加深为主色，移除绿色悬停）、点缀金 `#E8B84B`/`#C9A227`、正文近黑 `#24292F`
- **效果**: 标题、链接、导航栏同属一个色系，页面视觉更沉稳统一

### 2. 字体精简 + 中文字体栈
- **文件**: `styles.scss`
- **修改**: 移除 6 个未使用的 Google 字体 @import 与标题 PT Serif，改用系统字体栈并加入 `PingFang SC` / `Microsoft YaHei` 等中文字体
- **效果**: 中英文观感一致，首屏加载更快

### 3. 首页新增"近期动态 / News"栏
- **文件**: `zh/index.qmd`, `en/index.qmd`
- **新增**: bio 之后的日期前缀新闻流（浅灰底 + 左侧藏青竖线卡片，`.news-list`）
- **风格参考**: jackwbaker.com 的 News 栏（取其克制风格，非照抄）

### 4. 首页细节优化
- **文件**: `zh/index.qmd`, `en/index.qmd`, `styles.scss`, `images/`
- **修改**: bio 移除对导师的描述性语句，聚焦个人；教育经历日期加粗；奖项年份灰字前置对齐（`.award-year`）
- **新增**: `images/Jiajun_profile_square.png` —— 原照片为圆形裁剪（四角透明），经邻近像素扩散填充重建为方形照片，配合圆角矩形相框样式展示

### 5. 学术成果页降噪
- **文件**: `zh/publications.qmd`, `en/publications.qmd`
- **修改**: 移除小节标题 emoji；"链接/-PDF-" 统一为藏青描边 `[DOI]`/`[PDF]` 徽章（`.pub-badge`，悬停反色）；顶部 callout 链接框压缩为一行内联学者主页链接

### 6. 页面宽度与页脚
- **文件**: `styles.scss`, `zh/_quarto.yml`, `en/_quarto.yml`
- **修改**: 内容最大宽度 1400px → 1150px，获得舒适行宽；页脚改为一行式 `© 2026 姓名 · 使用 Quarto 构建`
- **新增**: 语言切换按钮徽章样式（`#language-switcher`，悬停金色反色）

### 7. 验收反馈修正
- **文件**: `styles.scss`, `zh/publications.qmd`, `en/publications.qmd`
- **修改**: 语言切换徽章垂直居中对齐导航栏（flex 布局 + 紧凑内边距）；学者主页链接增加灰色小图标并保留文字（`bi-google`/`bi-fingerprint`/`bi-people-fill`，`.profile-icon`）；右侧"该页面内容"目录子级始终展开（覆盖 Quarto 默认 `collapse` 折叠行为），恢复 Sustainability 等子分类导航

## 2026-04-23

### 1. 导航栏颜色调整
- **文件**: `styles.scss`, `zh/_quarto.yml`, `en/_quarto.yml`
- **修改**: 导航栏背景从深绿色 `#355E3B` 改为墨水蓝 `#1B3A5C`
- **原因**: 提升学术感，更稳重

### 2. 导航栏文字颜色调整
- **文件**: `styles.scss`
- **修改**: 导航栏文字（标题、链接）从灰色改为白色 `#ffffff`
- **新增**: SCSS变量 `$navbar-fg`（文字色）和 `$navbar-hl`（活跃色）
- **活跃色**: 金珀色 `#E8B84B`，用于当前页高亮和悬停效果

### 3. 主页布局比例调整
- **文件**: `styles.scss`
- **修改**: 主页英雄区域从左右对称改为左侧照片 30% / 右侧内容 70%
- **原因**: 简介内容较多，右侧需要更多空间，视觉更平衡

### 4. 新增学术成果
- **文件**: `en/publications.qmd`, `zh/publications.qmd`
- **新增**: Du, J. et al. (2026), Structures, 放在"高性能结构体系"部分首位
- **PDF**: `pdf/Str2026-Seismic-response-of-a-prefabricated-substation.pdf`

### 5. 页面内容加宽
- **文件**: `styles.scss`
- **修改**: 页面整体最大宽度从默认的 ~900px 扩大到 1400px，减少两侧留白
- **原因**: 内容较多时两侧留白过大，加宽后内容展示更充分
