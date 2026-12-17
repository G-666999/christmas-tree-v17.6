# christmas-tree-v17.6 🎄

一个单文件、零依赖的动态圣诞主题网页：闪烁彩灯的圣诞树、飘落雪花、树下礼物盒，纯原生 HTML / CSS / JavaScript 实现，可直接部署到 GitHub Pages。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 页面入口，样式与脚本全部内联，双击即可在浏览器打开 |
| `.nojekyll` | 告知 GitHub Pages 跳过 Jekyll 构建，保证静态页面原样发布 |

## 部署到 GitHub Pages（网页上传方式，无需装 git）

1. 登录 GitHub，新建一个仓库（Repository），名字可填 `christmas-tree-v17.6`，设为 Public 或 Private 均可。
2. 进入仓库，点击 **Add file → Upload files**，把 `index.html` 和 `.nojekyll` 拖进去（`.nojekyll` 是隐藏文件，需在文件选择器里显示隐藏文件，或用命令行方式上传）。
3. 下拉到页面底部，点击 **Commit changes**。
4. 打开仓库 **Settings → Pages**：
   - **Source** 选择 `Deploy from a branch`；
   - **Branch** 选择 `main`（或 `master`），目录选 `/ (root)`，点击 **Save**。
5. 等待约 1–2 分钟，刷新该页面，上方会出现发布地址：
   `https://<你的用户名>.github.io/christmas-tree-v17.6/`

## 部署到 GitHub Pages（git 命令方式）

> 需要本机已安装 Git 并完成 GitHub 登录 / 凭证配置。

```bash
# 在本目录下执行
git init
git add index.html .nojekyll
git commit -m "feat: christmas tree v17.6"

# 关联你在 GitHub 上新建的空仓库
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git branch -M main
git push -u origin main
```

推送后同样在 **Settings → Pages** 中选择 `main` 分支、`/ (root)` 目录并保存即可。

## 本地预览

直接用浏览器打开 `index.html`；无需构建、无需联网、不依赖任何外部图片或 CDN。
