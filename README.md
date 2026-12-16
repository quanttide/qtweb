# 量潮开源社区

量潮开源社区（qtweb）——quanttide.com 的站点仓：以社区门户的形式呈现量潮的一系列主体结构（创始人、公司、联盟、实训基地等），是各主体与各站的总入口。

## 结构

```
qtweb/
├── index.html                    # 社区门户首页
├── .well-known/security.txt      # 安全联系文件（RFC 9116）
├── .github/workflows/deploy.yml  # release / 手动触发 → OSS qtweb-site → 刷 CDN quanttide.com
├── README.md / CHANGELOG.md / LICENSE
```

## 部署

推送 `main` 或手动触发 `Deploy to OSS`：静态文件上传 `oss://qtweb-site/` 根（quanttide.com 现行源），刷新 CDN。
