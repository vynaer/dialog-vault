# 回声收录库 · 全量加密备份

`vault-backup.enc` 是整个 `dialog_vault` 项目（data 全量索引 + 每条原文 +
legacy 旧窗口 + inbox 原始快照 + 工具脚本 + 前端模板）的 zip，
用 AES-256-GCM 加密（口令 = 站点口令，PBKDF2-SHA256 210000 次）。
没有口令解不开；口令丢了无法恢复。

单文件下载若中途断掉，用 `vault-backup.enc.000`、`.001` … 按序拼回，
`manifest.json` 里有每片大小与 sha256（拼完对一次 total_sha256）。

恢复：`node tools/backup_crypt.js dec vault-backup.enc vault.zip <口令文件>`
再解压 zip 回 `D:\dialog_vault` 即可。
