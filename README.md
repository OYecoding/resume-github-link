# resume-github-link

用于通过 GitHub Pages 发布在线简历链接。

## 文件说明

- `index.html`：简历预览页，适合发给 BOSS 直聘。
- `resume.pdf`：实际简历 PDF 文件。

## 推荐链接

启用 GitHub Pages 后，推荐发送这个页面链接：

```text
https://你的GitHub用户名.github.io/resume-github-link/
```

如果只想发 PDF 直链，也可以使用：

```text
https://你的GitHub用户名.github.io/resume-github-link/resume.pdf
```

## 发布步骤

1. 在 GitHub 创建一个公开仓库，仓库名建议为 `resume-github-link`。
2. 把本目录内容推送到该仓库的 `main` 分支。
3. 打开仓库 `Settings -> Pages`。
4. Source 选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/root`。
6. 保存后等待 1-2 分钟，即可访问 GitHub Pages 链接。
