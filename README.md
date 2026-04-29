# maxmaxchong.top — 个人主页

Max Chong 的个人主页，托管在 [maxmaxchong.top](https://maxmaxchong.top)。

纯静态单页，无需后端，直接由 Nginx 或 Cloudflare Pages 托管。

## 文件结构

```
maxchong-site/
├── index.html   个人主页（项目导航 + 简介）
├── .gitignore
├── LICENSE
└── README.md
```

## 部署

只需把 `index.html` 放到 Nginx 的 `root` 目录即可：

```nginx
root /var/www/maxchong-site;
```

## 关联项目

| 项目 | 仓库 | 路径 |
|------|------|------|
| AAPL 财报预测 | [aapl-earnings-predictor](https://github.com/maxmaxchong/aapl-earnings-predictor) | `/predictions/aapl/` |

## License

MIT
