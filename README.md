# MC Schematics 投影分享站

一个基于纯静态前端构建、托管在 Cloudflare Pages 的 Minecraft 生电投影（`.litematic`）在线检索与下载站。

- **在线访问**：[https://mc.acelice.date](https://mc.acelice.date)
- **项目仓库**：[yhssyzgg-code/mc-schematics](https://github.com/yhssyzgg-code/mc-schematics)

---

## 添加投影

> [!TIP]
> 可以通过以下任意一种方式添加新投影：
>
> - **方式一：快捷表单投稿（推荐）**  
>   **[点击此处打开投影投稿窗口（GitHub Issue）](https://github.com/yhssyzgg-code/mc-schematics/issues/new?title=%5B%E6%8A%95%E7%A8%BF%E6%8A%95%E5%BD%B1%5D%20%E8%AF%B7%E5%A1%AB%E5%86%99%E6%8A%95%E5%BD%B1%E5%90%8D%E7%A7%B0&body=%23%23%20%E6%8A%95%E5%BD%B1%E4%BF%A1%E6%81%AF%0A-%20**%E6%8A%95%E5%BD%B1%E5%90%8D%E7%A7%B0**%EF%BC%9A%0A-%20**%E5%8E%9F%E4%BD%9C%E8%80%85**%EF%BC%9A%0A-%20**%E9%80%82%E7%94%A8%20MC%20%E7%89%88%E6%9C%AC**%EF%BC%9A%0A-%20**%E5%BB%BA%E8%AE%AE%E5%88%86%E7%B1%BB**%EF%BC%9A%E6%89%93%E5%8C%85%E4%B8%8E%E5%AD%98%E5%82%A8%20%2F%20%E7%86%94%E7%82%89%E4%B8%8E%E7%83%A7%E7%82%BC%20%2F%20%E5%88%B7%E6%80%AA%E4%B8%8E%E5%86%9C%E5%9C%BA%20%2F%20%E5%88%B7%E7%9F%B3%E5%88%B7%E6%B2%99%E4%B8%8E%E5%A4%8D%E5%88%B6%20%2F%20%E5%85%B6%E4%BB%96%0A-%20**%E7%AE%80%E4%BB%8B%E4%B8%8E%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E**%EF%BC%9A%0A%0A%23%23%20%E6%8A%95%E5%BD%B1%E6%96%87%E4%BB%B6%0A%EF%BC%88%E8%AF%B7%E7%9B%B4%E6%8E%A5%E5%B0%86%20.litematic%20%E6%88%96%20.zip%20%E6%96%87%E4%BB%B6%E6%8B%96%E6%8B%BD%E5%88%B0%E6%AD%A4%E5%A4%84%E4%B8%8A%E4%BC%A0%EF%BC%89)**  
>   *打开后填写投影名称、作者与简介，将 `.litematic`（或 `.zip`）文件拖入输入框提交即可。*
>
> - **方式二：直接上传文件（仓库维护者 / PR）**  
>   **[点击此处直接上传投影至 `files/` 目录](https://github.com/yhssyzgg-code/mc-schematics/upload/main/files)**  
>   *支持 `.litematic`、`.schem`、`.schematic`、`.nbt` 格式，上传后同步更新 `index.html` 清单即可生效。*

---

## 主要特性

- **分类与检索**：支持按用途分类筛选（打包与存储、熔炉与烧炼、刷怪与农场、刷石刷沙与复制等）以及关键词实时搜索。
- **直链分享**：支持中文文件名，支持一键下载投影文件或复制单文件直链分享给好友。
- **自动部署**：纯静态 HTML + 资源文件结构，推送至 GitHub `main` 分支后由 Cloudflare Pages 自动构建上线。
- **本地自动化维护**：配合本地扫描脚本，放入新投影后可自动计算文件大小、提取作者信息并同步更新页面清单。

## 目录结构

```text
mc-schematics/
├── index.html          # 网站主页面与投影清单配置
├── files/              # 存放 .litematic 等投影文件
└── README.md           # 项目说明与投影投稿入口
```

## 版权与致谢

本站收录的投影文件均在条目说明中标注了对应原作者，版权归原作者所有，仅供学习与游玩交流。如涉及署名修正或下架需求，请提交 [Issue](https://github.com/yhssyzgg-code/mc-schematics/issues) 联系。
