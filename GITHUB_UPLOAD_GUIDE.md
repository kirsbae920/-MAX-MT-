# 聚财MAX-MT 仓库发布

完整解压后，把聚财MAX-MT 文件夹内的内容复制到新的空仓库根目录，包含 .github、.gitignore、.gitattributes 和 .env.example。不要复制其他仓库的 .git。提交前确认不含本机配置、数据和密钥。使用 GitHub Desktop 提交并推送 main。

在 Actions 查看 CI。通过后选 Build Windows Release，再选 Run workflow。下载聚财MAX-MT-Windows-x64 Artifact 并完整解压。以 v 开头的标签还会触发 Release。原有 Release 步骤使用目录通配符，单个附件不保证保留子目录结构。请优先使用完整 Artifact，在正式分发前将已验收的整个目录压缩为一个 ZIP。
