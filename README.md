# 课题组学位论文材料归档

每人使用自己的分支，按下表提交三类材料。`main` 只保留本指南。请勿向 `main` 推送材料、合并个人分支或修改他人的分支。仓库成员可以查看其他分支，请先移除敏感信息。

| 根目录下的文件夹 | 需要上传的内容 |
| --- | --- |
| 小论文可编辑版 | Word 源文件，或完整的 LaTeX 工程（含图片、参考文献等依赖）。多篇论文请分文件夹存放，仅有 PDF 不够。 |
| 中期答辩 | 中期答辩 PPT，以及配套的中期报告（如有） |
| 开题报告 | 开题报告正文，建议保留可编辑版，可附开题答辩 PPT |

## 首次上传

先接受仓库邀请，向管理员确认自己的分支名。以下以 `zhangsan` 为例，执行前请将所有 `zhangsan` 替换为自己的分支名。

### 1. 拉取 main 并切换到已建好的个人分支

```bash
git clone -b main https://github.com/HeadphoneSang/lab-thesis-materials.git
cd lab-thesis-materials
git switch --track origin/zhangsan
git branch --show-current
```

确认最后一行显示自己的分支名再放文件。如果切换失败，请运行 `git branch -r` 核对远程分支，先联系管理员确认分支已创建。

### 2. 在仓库根目录新建文件夹并放入材料

用文件管理器打开刚下载的 lab-thesis-materials 文件夹，按下例整理。保留 README.md，关闭正在编辑的文档，避免上传临时文件。

```text
lab-thesis-materials/
├── README.md
├── 小论文可编辑版/
│   └── 张三-论文题目.docx
├── 中期答辩/
│   └── 张三-中期答辩.pptx
└── 开题报告/
    └── 张三-开题报告.docx
```

### 3. 核对并推送

```bash
git add -- "小论文可编辑版" "中期答辩" "开题报告"
git status
```

确认当前分支和待提交文件都正确后执行以下命令。

```bash
git commit -m "张三：提交学位论文材料"
git push
```

打开 GitHub 仓库页面，从左上角分支菜单选择自己的分支，确认三类文件齐全。无需发起 Pull Request。

## 后续更新

在原仓库目录中先执行以下命令，再修改文件。

```bash
git switch zhangsan
git pull --ff-only
```

修改后重复第 3 步，提交说明写清本次更新内容。如果拉取或推送失败，请保留本地文件并联系管理员，避免强制推送。
