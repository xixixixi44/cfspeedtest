# Cloudflare CDN Speed Test Web App

一个美观的网页版本的Cloudflare CDN速度测试工具，可以部署到Cloudflare Pages。

## 功能特性

- 🌍 多地区节点测试（北美、欧洲、亚洲等）
- ⚡ 实时测试进度显示
- 📊 详细的结果统计
- 📱 响应式设计，支持移动端
- 🎨 现代化的UI设计
- 📋 一键复制IP地址

## 如何使用

1. 输入你的域名（必须使用Cloudflare CDN）
2. 选择要测试的地区
3. 设置每个CIDR的采样数量
4. 点击"开始测试"

## 部署到Cloudflare Pages

### 方法一：通过GitHub（推荐）

1. 将这个项目推送到GitHub仓库
2. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com)
3. 进入 Pages 页面
4. 点击 "Create a project"
5. 选择 "Connect to Git"
6. 选择你的GitHub仓库
7. 部署设置：
   - Build command: 留空
   - Build output directory: `/`
   - Root directory: `/`
8. 点击 "Save and Deploy"

### 方法二：直接上传

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com)
2. 进入 Pages 页面
3. 点击 "Upload assets"
4. 拖拽整个 `cf-speedtest-web` 文件夹
5. 设置项目名称
6. 点击 "Deploy site"

## 技术说明

由于浏览器环境的限制，网页版与Python版本相比有以下差异：

1. **测试方式**：使用 `fetch()` API 而不是原始socket连接
2. **性能指标**：主要测量 TTFB（首字节时间）
3. **并发控制**：使用较小的批次大小避免浏览器限制
4. **跨域限制**：需要通过 `/cdn-cgi/trace` 端点获取colo信息

## 性能优化

- 默认批量大小设置为5，避免浏览器并发限制
- 采样数量限制在100以内，确保测试速度
- 添加了适当的延迟避免请求过于频繁

## 浏览器兼容性

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 自定义

你可以通过修改以下部分来自定义工具：

- `CF_IPV4_CIDRS`: Cloudflare IP段
- `COLO_MAP`: 数据中心映射
- CSS样式: 修改外观和主题

## 注意事项

- 确保你的域名已接入Cloudflare CDN
- 某些浏览器可能限制并发请求数量
- 测试结果可能因网络条件而异
- HTTPS环境下工作最佳
