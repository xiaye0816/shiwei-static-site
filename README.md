# 拾微静态站

这是 ShaoGuoQing 的新个人静态网站源码。它不依赖构建工具，腾讯云 COS 静态网站托管可以直接上传整个目录。

## 文件结构

- `index.html`：首页
- `404.html`：静态托管错误页
- `assets/`：样式、脚本、图片和图标
- `robots.txt`、`sitemap.xml`：搜索引擎文件

## 本地预览

```bash
python3 -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 腾讯云 COS 托管建议

1. 创建 COS 存储桶，地域建议选择离主要访问者近的中国大陆地域。
2. 开启静态网站功能。
3. 索引文档设为 `index.html`，错误文档设为 `404.html`。
4. 上传本目录里的所有文件。
5. 绑定自定义域名 `www.shaoguoqing.com`。
6. 将域名解析 CNAME 到 COS 提供的静态网站访问域名。

## 备案

页脚里的 `ICP 备案号待确认` 需要替换成腾讯云备案系统中的真实备案号，并链接到 `https://beian.miit.gov.cn/`。
