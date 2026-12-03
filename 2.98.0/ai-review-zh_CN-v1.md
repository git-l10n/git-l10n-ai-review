🔍 Review Report

  - Review score: 97/100
  - Total entries: 117
  - Perfect (no issue): 106
  - With issues: 12

  - Critical (P0): 0
  - Major (P1): 1
  - Minor (P2): 11

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. "unable to commit alternates file"
     - Severity: P1
     - description: 此处 commit_lock_file 原子替换目标文件，译为“提交 alternates 文件”会误导用户以为是
       Git 提交。
     - suggest-msgstr: "无法将更新写入 alternates 文件"

  2. "--merge requires an ongoing merge, cherry-pick, revert or rebase"
     - Severity: P2
     - description: 术语表及现有译文统一使用“拣选”。
     - suggest-msgstr: "--merge 需要一个正在进行的合并、拣选、还原或变基操作"

  3. "failed to commit object transaction"
     - Severity: P2
     - description: “提交对象”易被理解为 Git 术语 commit
       object，产生歧义；且与同文件中“无法提交引用事务：%s”的句式不一致。
     - suggest-msgstr: "无法提交对象事务"

  4. "You're on a case-insensitive filesystem, and the remote you are\\ntrying
       to fetch from has references that only differ in casing. It\\nis
       impossible to store such references with the 'files' backend. You\\ncan
       either accept this as-is, in which case you won't be able to\\nstore all
       remote references on disk. Or you can alternatively\\nmigrate your
       repository to use the 'reftable' backend with the\\nfollowing
       command:\\n\\n    git refs migrate
       --ref-storage-format=reftable\\n\\nPlease keep in mind that not all
       implementations of Git support this\\nnew format yet. So if you use
       tools other than Git to access this\\nrepository it may not be an option
       to migrate to reftables.\\n"
     - Severity: P2
     - description: 末句“不是一个可选项”生硬，原文提示外部工具的兼容性可能使迁移不可行。
     - suggest-msgstr: "您处于不区分大小写的文件系统中，而您正在尝试获取的远程仓库具有仅在\\n大小写上不同的引用。使用
       'files'
       后端无法存储此类引用。您可以接受\\n这种情况，但这意味着您无法在磁盘上存储所有远程引用。或者，您也可以\\n使用以下命令将仓库迁移到使用
       'reftable' 后端：\\n\\n    git refs migrate
       --ref-storage-format=reftable\\n\\n请注意，并非所有 Git 实现都支持这种新格式。因此，如果您使用
       Git\\n以外的工具访问此仓库，可能无法迁移到 reftable。\\n"

  5. "cannot resolve 'simple' push to a single destination"
     - Severity: P2
     - description: 错误提示是无法确定唯一推送目标，“解析至单一目标”不够明确。
     - suggest-msgstr: "无法确定 'simple' 推送的唯一目标"

  6. "cannot squash %s (%s) that does not target base commit without '--edit'"
     - Severity: P2
     - description: 应明确未使用 --edit 时的限制，以及挤压对象所指向的目标。
     - suggest-msgstr: "未使用 '--edit' 时，无法挤压未以基础提交为目标的 %s (%s)"

  7. "could not copy resolution for '%s'"
     - Severity: P2
     - description: rerere 此处复制的是已解决冲突后的文件内容，“解决方案”容易理解为待执行的方法。
     - suggest-msgstr: "无法复制 '%s' 的冲突解决结果"

  8. "override notes behavior for the range diff"
     - Severity: P2
     - description: 两个“的”造成歧义，且未明确是覆盖 range-diff 使用的注解设置。
     - suggest-msgstr: "覆盖 range-diff 的注解设置"

  9. "path too long (%d char, SHA1: %s): %s"
     - Severity: P2
     - description: 量词缺失。两种复数形式都应使用“个字符”。
     - msgid-plural: "path too long (%d chars, SHA1: %s): %s"
     - suggest-msgstr: [0]="路径太长（%d 个字符，SHA1：%s）：%s", [1]="路径太长（%d
       个字符，SHA1：%s）：%s"

  10. "squashing %s (%s) would discard its message, please combine them using
       '--edit'"
      - Severity: P2
      - description: “合并它们”的指代不明，应点明要合并的是提交说明。
      - suggest-msgstr: "挤压 %s (%s) 会丢弃其提交说明，请使用 '--edit' 合并提交说明"

  11. "squashing %s (%s) would overwrite 'squash!' message, please combine them
        using '--edit'"
      - Severity: P2
      - description: “合并它们”的指代不明，应点明要合并的是提交说明。
      - suggest-msgstr: "挤压 %s (%s) 会覆盖 'squash!' 提交说明，请使用 '--edit' 合并提交说明"

  12. "too many nested lazy fetches (%d); is a promisor remote pointing at the
        repository itself?"
      - Severity: P2
      - description: promisor remote 与术语表及现有译文“承诺者远程”不一致。
      - suggest-msgstr: "嵌套的延迟获取过多（%d）；是否有承诺者远程指向仓库自身？"

For full review details, see the report JSON file

