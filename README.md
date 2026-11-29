# Carrot 的博客

在思源写作，只把选中的文档发布到 `content/posts/`。GitHub 存源码，Vercel 从 `main` 构建；不启用 GitHub Pages，也不提交 `public/`。

## 本地预览

使用 Hugo **0.170.1**（与 `vercel.json` 一致）。在仓库根目录运行：

```sh
git submodule update --init --recursive
hugo server
```

打开 <http://localhost:1313/>，示例文章在 `/posts/hello-blog/`。首页介绍在 `hugo.toml` 的 `params.homeInfoParams` 中修改，不需要改主题。

停止预览后，运行 `hugo` 生成 `public/`。也可以用保留的测试域名检查绝对链接，不需要配置 DNS：

```sh
HUGO_BASEURL=https://blog.example.test/ hugo &&
  grep -Fq 'https://blog.example.test/posts/hello-blog/' public/index.html &&
  grep -Fq '<link>https://blog.example.test/posts/hello-blog/</link>' public/index.xml &&
  test -s public/posts/hello-blog/index.html && test -s public/images/publish-flow.svg
```

## 首次部署

1. 把仓库源码（包括 `.gitmodules` 和 `themes/PaperMod` 子模块指针）提交、推送到 GitHub 的 `main` 分支。
2. 在 Vercel 导入仓库，根目录选仓库根目录，生产分支选 `main`。仓库已配置 Hugo 预设、构建命令 `hugo`、输出目录 `public` 和 Hugo 版本。
3. 获取项目的稳定 `*.vercel.app` 域名后，在 Vercel 的 Production 环境把 `HUGO_BASEURL` 设为该地址（包含 `https://` 和末尾 `/`），重新部署，检查首页、文章和 `/index.xml`。初始 `baseURL = "/"` 不指定生产域名，不能用作正式 RSS 的订阅基址。
4. 绑定自有域名时，仅在 Vercel 项目中添加 `blog.` 子域名，并按提示给该子域名添加 DNS 记录，不改主域名。将 `hugo.toml` 的 `baseURL` 改成正式 HTTPS 地址，移除临时的 `HUGO_BASEURL` 覆盖，推送并重新部署。确认文章和 RSS 链接都指向正式域名。

## 从思源发布：同一篇文章发两次

在思源「发布工具」中选择 GitHub Markdown 发布，目标设为本仓库、`main`、`content/posts/`。授权只限目标仓库所需的内容写入权限，不要把令牌放进仓库。Front matter 的 `title`、`date`、`slug` 可参考 `content/posts/hello-blog.md`；`summary` 可选。

- **首次发布**：选一篇允许公开的样文，带截图和思源块引用。选定不随标题变动的目标文件名和 `slug`。确认截图一并发布（如存到 `static/images/`，正文引用 `/images/文件名`）；将块引用转换为可公开的文本或公开链接，检查没有夹带私人内容、`siyuan://` 或本机路径，再发布。部署后在未登录思源的浏览器检查首页摘要、正文、图片和引用。
- **更新验证**：在思源改标题和一段正文，覆盖原 Markdown 文件，保留原 `slug`。检查 GitHub 没有新增第二篇文章，原 URL 显示新标题和新正文，首页与 RSS 均只列一条。日常修改仍在思源进行。
