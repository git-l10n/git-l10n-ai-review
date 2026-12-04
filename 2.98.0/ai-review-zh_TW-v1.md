🔍 Review Report

  - Review file: po/zh_TW.po
  - Review range: git-po/master..HEAD
  - Base commit: 566b6997dd47 (git-po/master)
  - Head commit: 1279d84de2ab (HEAD)
  - Commits: 7
    - 1279d84de2ab l10n: zh_TW: sync with Weblate
    - fc57ea9456bf l10n: zh_TW: sync with Weblate
    - 6e3c4e4fde1d l10n: zh_TW: sync with Weblate
    - 8a405b3b7cd4 l10n: zh_TW: sync with Weblate
    - 57af46ab73dc l10n: zh_TW: sync with Weblate
    - 3d4c11449837 l10n: zh_TW: sync with Weblate
    - ee56719f7bae po/zh_TW: update base

  - Review score: 95/100
  - Total entries: 1424
  - Perfect (no issue): 1300
  - With issues: 124

  - Critical (P0): 6
  - Major (P1): 81
  - Minor (P2): 37

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. The two contrasting objects are translated the same way, so the message no
     longer distinguishes them. Source says "'%s' points to a replaced object
     of type '%s'" and "'%s' points to a replacement object of type '%s'". Both
     lines are translated as "指向「%s」類型的取代物件".
     - `severity: P0`
     - `msgid: "Objects must be of the same type.\\n'%s' points to a replaced object of type '%s'\\nwhile '%s' points to a replacement object of type '%s'."`
     - `msgstr: "物件必須屬於同一類型。\\n「%s」指向「%s」類型的取代物件\\n而「%s」指向「%s」類型的取代物件。"`
     - `suggest_msgstr: "物件必須屬於同一類型。\\n「%s」指向類型為「%s」的被取代物件\\n而「%s」指向類型為「%s」的取代用物件。"`

  2. "trailer" is a Git trailer (for example Signed-off-by), not a signature.
     Source: "empty trailer token in trailer '%.*s'". Translation:
     "簽名「%.*s」的鍵為空".
     - `severity: P0`
     - `msgid: "empty trailer token in trailer '%.*s'"`
     - `msgstr: "簽名「%.*s」的鍵為空"`
     - `suggest_msgstr: "結尾資訊「%.*s」的鍵為空"`

  3. "the first usage" means the first command synopsis, not a first-time user.
     Source: "Run \"git rev-parse --parseopt -h\" for more information on the
     first usage." Translation: "初次使用時執行「git rev-parse --parseopt -h」來取得更多資訊。"
     - `severity: P0`
     - `msgid: "git rev-parse --parseopt [<options>] -- [<args>...]\\n   or: git rev-parse --sq-quote [<arg>...]\\n   or: git rev-parse [<options>] [<arg>...]\\n\\nRun \\\"git rev-parse --parseopt -h\\\" for more information on the first usage."`
     - `msgstr: "git rev-parse --parseopt [<選項>] -- [<引數>...]\\n   或者：git rev-parse --sq-quote [<引數>...]\\n   或者：git rev-parse [<選項>] [<引數>...]\\n\\n初次使用時執行「git rev-parse --parseopt -h」來取得更多資訊。"`
     - `suggest_msgstr: "git rev-parse --parseopt [<選項>] -- [<引數>...]\\n   或者：git rev-parse --sq-quote [<引數>...]\\n   或者：git rev-parse [<選項>] [<引數>...]\\n\\n關於第一種用法，請執行「git rev-parse --parseopt -h」取得更多資訊。"`

  4. "badly quoted" means malformed quotation marks, not parentheses. Source:
     "line is badly quoted: %s". Translation: "某列不應該被括號括住：%s".
     - `severity: P0`
     - `msgid: "line is badly quoted: %s"`
     - `msgstr: "某列不應該被括號括住：%s"`
     - `suggest_msgstr: "列的引號格式錯誤：%s"`

  5. "load rewriting config" means load the notes rewrite configuration for a
     command. "重新載入" means reload. Source: "load rewriting config for <command>
     (implies --stdin)". Translation: "重新載入 <命令> 的組態（隱含 --stdin）".
     - `severity: P0`
     - `msgid: "load rewriting config for <command> (implies --stdin)"`
     - `msgstr: "重新載入 <命令> 的組態（隱含 --stdin）"`
     - `suggest_msgstr: "載入 <命令> 的改寫組態（隱含 --stdin）"`

  6. The hint's second form drops the literal "./" that the message exists to
     suggest, and "你在說" does not mean "Did you mean". Source: "hint: Did you
     mean ':%d:%s' aka ':%d:./%s'?". Translation: "提示：你在說「:%d:%s」，即「:%d:%s」嗎？".
     - `severity: P0`
     - `msgid: "path '%s' is in the index, but not '%s'\\nhint: Did you mean ':%d:%s' aka ':%d:./%s'?"`
     - `msgstr: "「%s」路徑在索引，但不是「%s」\\n提示：你在說「:%d:%s」，即「:%d:%s」嗎？"`
     - `suggest_msgstr: "路徑「%s」在索引中，但不是「%s」\\n提示：您是指「:%d:%s」，也就是「:%d:./%s」嗎？"`

  7. The condition for the prompt is omitted. Source: "By default send-email
     prompts before sending whenever this occurs." Translation: "預設 send-email
     會給出提示。"
     - `severity: P1`
     - `msgid: "    The Cc list above has been expanded by additional\\n    addresses found in the patch commit message. By default\\n    send-email prompts before sending whenever this occurs.\\n    This behavior is controlled by the sendemail.confirm\\n    configuration setting.\\n\\n    For additional information, run 'git send-email --help'.\\n    To retain the current behavior, but squelch this message,\\n    run 'git config --global sendemail.confirm auto'.\\n\\n"`
     - `msgstr: "    以上的 CC 清單已經用修補檔提交說明中發現的位址進行展開。\\n    預設 send-email 會給出提示。這個行為由\\n    sendemail.confirm 組態項目控制。\\n\\n    更多資訊，請執行「git send-email --help」。\\n    要保持目前行為，但不顯示此訊息，請執行「git config --global\\n    sendemail.confirm auto」。\\n\\n"`
     - `suggest_msgstr: "    以上的 CC 清單已經用修補檔提交說明中發現的其他位址展開。\\n    發生這種情況時，send-email 預設會在寄出前提示。這個行為由\\n    sendemail.confirm 組態項目控制。\\n\\n    更多資訊，請執行「git send-email --help」。\\n    要保持目前行為，但不顯示此訊息，請執行「git config --global\\n    sendemail.confirm auto」。\\n\\n"`

  8. "clean" means the working directory has no uncommitted changes. "提交乾淨"
     says the directory has been committed cleanly. Source: "Once your working
     directory is clean". Translation: "一旦您工作目錄提交乾淨後".
     - `severity: P1`
     - `msgid: "  (Once your working directory is clean, run \\\"git rebase --continue\\\")"`
     - `msgstr: "  （一旦您工作目錄提交乾淨後，執行「git rebase --continue」）"`
     - `suggest_msgstr: "   （工作目錄乾淨後，執行「git rebase --continue」）"`

  9. "amend" means revise the current commit, not apply a patch. Source: "to
     amend the current commit". Translation: "修補目前提交".
     - `severity: P1`
     - `msgid: "  (use \\\"git commit --amend\\\" to amend the current commit)"`
     - `msgstr: "  （使用「git commit --amend」修補目前提交）"`
     - `suggest_msgstr: "   （使用「git commit --amend」修正目前提交）"`

  10. "bare repository" is already translated as "裸版本庫" in this file (for
      example "create a bare repository"). This new string uses "純版本庫". Source:
      "%s reset is not allowed in a bare repository". Translation:
      "無法對純版本庫進行%s重設". The missing space also glues the reset mode to "重設".
      - `severity: P1`
      - `msgid: "%s reset is not allowed in a bare repository"`
      - `msgstr: "無法對純版本庫進行%s重設"`
      - `suggest_msgstr: "無法在裸版本庫中進行 %s 重設"`

  11. "stage #0" is an index stage number, not the staging area. Source: "%s:
      cannot drop to stage #0". Translation: "%s：無法落到暫存區 #0".
      - `severity: P1`
      - `msgid: "%s: cannot drop to stage #0"`
      - `msgstr: "%s：無法落到暫存區 #0"`
      - `suggest_msgstr: "%s：無法降到階段 #0"`

  12. The glossary maps "merge base" to "合併基底", and "exactly one" is a
      requirement, not "只需要" (only needs). Source: "'%s': need exactly one
      merge base". Translation: "「%s」：只需要一個合併基礎".
      - `severity: P1`
      - `msgid: "'%s': need exactly one merge base"`
      - `msgstr: "「%s」：只需要一個合併基礎"`
      - `suggest_msgstr: "「%s」：必須恰好有一個合併基底"`

  13. Same term error as the previous message. Source: "need exactly one merge
      base with branch". Translation: "只需要與分支的一個合併基礎".
      - `severity: P1`
      - `msgid: "'%s': need exactly one merge base with branch"`
      - `msgstr: "「%s」：只需要與分支的一個合併基礎"`
      - `suggest_msgstr: "「%s」：與分支之間必須恰好有一個合併基底"`

  14. The second sentence is ungrammatical and drops "specific". Source: "See
      'git help <command>' or 'git help <concept>' to read about a specific
      subcommand or concept." Translation: "以取得提供子指令或概念說明". "concept guides" is
      also reduced to "概念說明".
      - `severity: P1`
      - `msgid: "'git help -a' and 'git help -g' list available subcommands and some\\nconcept guides. See 'git help <command>' or 'git help <concept>'\\nto read about a specific subcommand or concept.\\nSee 'git help git' for an overview of the system."`
      - `msgstr: "指令「git help -a」和「git help -g」顯示可用的子指令和一些概念說明。\\n檢視「git help <命令>」或「git help <概念>」以取得提供子指令或概念\\n說明。\\n有關系統概述，檢視「git help git」。"`
      - `suggest_msgstr: "命令「git help -a」和「git help -g」會列出可用的子命令和一些概念指引。\\n請執行「git help <命令>」或「git help <概念>」，閱讀特定子命令或概念的說明。\\n系統概覽請參閱「git help git」。"`

  15. In Git, a "funny ref" is a ref whose name is not acceptable, not a
      humorous one. Source: "Ignoring funny ref '%s' locally". Translation:
      "在本機忽略可笑的引用「%s".
      - `severity: P1`
      - `msgid: "* Ignoring funny ref '%s' locally"`
      - `msgstr: "* 在本機忽略可笑的引用「%s」"`
      - `suggest_msgstr: "* 在本機忽略異常的引用「%s」"`

  16. The check fails when either side of an --anonymize-map entry is empty,
      not only the key. Source: "--anonymize-map token cannot be empty".
      Translation: "--anonymize-map 的鍵不得為空".
      - `severity: P1`
      - `msgid: "--anonymize-map token cannot be empty"`
      - `msgstr: "--anonymize-map 的鍵不得為空"`
      - `suggest_msgstr: "--anonymize-map 的對應字串不得為空"`

  17. "only applies with" means the option is valid only together with
      value-pattern. "僅套用至" means it is applied to that value. Source:
      "--fixed-value only applies with 'value-pattern'". Translation:
      "--fixed-value 僅套用至「value-pattern」".
      - `severity: P1`
      - `msgid: "--fixed-value only applies with 'value-pattern'"`
      - `msgstr: "--fixed-value 僅套用至「value-pattern」"`
      - `suggest_msgstr: "--fixed-value 只在搭配「value-pattern」時有效"`

  18. "revs" means revisions, which this file normally calls "修訂版", not "版本"
      (versions). Source: "cannot be used with revs". Translation: "無法和版本同時使用".
      - `severity: P1`
      - `msgid: "--no-index or --untracked cannot be used with revs"`
      - `msgstr: "--no-index 或 --untracked 無法和版本同時使用"`
      - `suggest_msgstr: "--no-index 或 --untracked 無法和修訂版同時使用"`

  19. "pack" is a packfile (封裝). "封包" is the glossary term for a network
      packet. Source: "cannot be used with a pack name". Translation:
      "無法與封包名稱一起使用".
      - `severity: P1`
      - `msgid: "--promisor cannot be used with a pack name"`
      - `msgstr: "--promisor 無法與封包名稱一起使用"`
      - `suggest_msgstr: "--promisor 無法與封裝名稱一起使用"`

  20. This is the git-annotate summary. "commit information" is not the commit
      message. Source: "Annotate file lines with commit information".
      Translation: "使用提交說明備註檔案列".
      - `severity: P1`
      - `msgid: "Annotate file lines with commit information"`
      - `msgstr: "使用提交說明備註檔案列"`
      - `suggest_msgstr: "以提交資訊標註檔案的每一列"`

  21. Git notes are "註解" elsewhere in this file, and "Fix conflicts" is not
      "修改衝突" (modify the conflicts). "abort" is also rendered as "終止" rather
      than "中止". Source: "Automatic notes merge failed. Fix conflicts in %s ...
      or abort the merge". Translation: "自動合併說明失敗。修改 %s 中的衝突 ... 終止合併".
      - `severity: P1`
      - `msgid: "Automatic notes merge failed. Fix conflicts in %s and commit the result with 'git notes merge --commit', or abort the merge with 'git notes merge --abort'.\\n"`
      - `msgstr: "自動合併說明失敗。修改 %s 中的衝突並且使用指令「git notes merge --commit」提交結果，或者使用指令「git notes merge --abort」終止合併。\\n"`
      - `suggest_msgstr: "自動合併註解失敗。請解決 %s 中的衝突，並用「git notes merge --commit」提交結果，或用「git notes merge --abort」中止合併。\\n"`

  22. "non-bare repository" is translated as "非純版本庫" instead of the established
      "裸版本庫", and "to match the work tree to HEAD" becomes the ungrammatical
      "將工作區符合到 HEAD".
      - `severity: P1`
      - `msgid: "By default, updating the current branch in a non-bare repository\\nis denied, because it will make the index and work tree inconsistent\\nwith what you pushed, and will require 'git reset --hard' to match\\nthe work tree to HEAD.\\n\\nYou can set the 'receive.denyCurrentBranch' configuration variable\\nto 'ignore' or 'warn' in the remote repository to allow pushing into\\nits current branch; however, this is not recommended unless you\\narranged to update its work tree to match what you pushed in some\\nother way.\\n\\nTo squelch this message and still keep the default behaviour, set\\n'receive.denyCurrentBranch' configuration variable to 'refuse'."`
      - `msgstr: "預設禁止更新非純版本庫的目前分支，因為您推送的內容將導致索引和工作區\\n不一致，並且將需要執行「git reset --hard」將工作區符合到 HEAD。\\n\\n您可以在遠端版本庫中將「receive.denyCurrentBranch」組態變數設定為\\n「ignore」或「warn」以允許推送到目前分支。然而不推薦這麼做，除非您\\n用某種方式將其工作區更新至您推送的狀態。\\n\\n若不想再看到此訊息且保持預設行為，請將「receive.denyCurrentBranch」\\n組態變數設定為「refuse」。"`
      - `suggest_msgstr: "預設禁止更新非裸版本庫的目前分支，因為您推送的內容將導致索引和工作區\\n不一致，並且需要執行「git reset --hard」讓工作區與 HEAD 一致。\\n\\n您可以在遠端版本庫中將「receive.denyCurrentBranch」組態變數設定為\\n「ignore」或「warn」以允許推送到目前分支。然而不推薦這麼做，除非您\\n用某種方式將其工作區更新至您推送的狀態。\\n\\n若不想再看到此訊息且保持預設行為，請將「receive.denyCurrentBranch」\\n組態變數設定為「refuse」。"`

  23. "bare repository" is "純版本庫" here, but the existing translation of "create
      a bare repository" is "建立裸版本庫". Source: "Cloning into bare repository
      '%s'...".
      - `severity: P1`
      - `msgid: "Cloning into bare repository '%s'...\\n"`
      - `msgstr: "拓製到純版本庫「%s」...\\n"`
      - `suggest_msgstr: "拓製到裸版本庫「%s」...\\n"`

  24. This unpack-trees error is "Cannot bind", not "Cannot merge". Source:
      "Entry '%s' overlaps with '%s'.  Cannot bind." Translation: "無法合併。".
      - `severity: P1`
      - `msgid: "Entry '%s' overlaps with '%s'.  Cannot bind."`
      - `msgstr: "條目「%s」和「%s」重疊。無法合併。"`
      - `suggest_msgstr: "條目「%s」和「%s」重疊。無法繫結。"`

  25. "revision" is translated as "版本" (version). The glossary and nearby
      strings use "修訂版". Source: "Failed to resolve '%s' as a valid revision."
      Translation: "解析為一個有效的版本".
      - `severity: P1`
      - `msgid: "Failed to resolve '%s' as a valid revision."`
      - `msgstr: "無法將「%s」解析為一個有效的版本。"`
      - `suggest_msgstr: "無法將「%s」解析為一個有效的修訂版。"`

  26. The modifiers are reversed. Source: "Failed to update main cache tree".
      Translation: "無法更新樹的主快取" (the tree's main cache).
      - `severity: P1`
      - `msgid: "Failed to update main cache tree"`
      - `msgstr: "無法更新樹的主快取"`
      - `suggest_msgstr: "無法更新主快取樹"`

  27. "mode" is translated as "參數" here, while the adjacent "Invalid ignored
      mode" correctly uses "模式". Source: "Invalid untracked files mode '%s'".
      Translation: "無效的未追蹤檔案參數「%s」".
      - `severity: P1`
      - `msgid: "Invalid untracked files mode '%s'"`
      - `msgstr: "無效的未追蹤檔案參數「%s」"`
      - `suggest_msgstr: "無效的未追蹤檔案模式「%s」"`

  28. This is the git-blame summary. "revision" is not "版本". Source: "what
      revision and author last modified each line". Translation: "最後修改的版本和修改者".
      - `severity: P1`
      - `msgid: "Show what revision and author last modified each line of a file"`
      - `msgstr: "顯示檔案每一列最後修改的版本和修改者"`
      - `suggest_msgstr: "顯示檔案每一列最後修改它的修訂版和作者"`

  29. "unregistered" reports a completed action. The paired "registered"
      message says "已對路徑註冊", but this one says "未對路徑註冊" (is not registered).
      Source: "Submodule '%s' (%s) unregistered for path '%s'".
      - `severity: P1`
      - `msgid: "Submodule '%s' (%s) unregistered for path '%s'\\n"`
      - `msgstr: "子模組「%s」（%s）未對路徑「%s」註冊\\n"`
      - `suggest_msgstr: "已取消子模組「%s」（%s）在路徑「%s」的註冊\\n"`

  30. remote.pushDefault names a remote, not a remote branch. Source: "now
      names the non-existent remote '%s'". Translation: "現命名成不存在的遠端分支「%s」".
      - `severity: P1`
      - `msgid: "The %s configuration remote.pushDefault in:\\n\\t%s:%d\\nnow names the non-existent remote '%s'"`
      - `msgstr: "位於下述位置的 %s 組態項目 remote.pushDefault：\\n\\t%s:%d\\n現命名成不存在的遠端分支「%s」"`
      - `suggest_msgstr: "位於下述位置的 %s 組態項目 remote.pushDefault：\\n\\t%s:%d\\n現在指定了不存在的遠端「%s」"`

  31. The introduction reverses who acted. Source: "We tried to guess what you
      meant by:" followed by the two attempts. Translation: "我們覺得您可能想要：", which
      reads as advice to the user.
      - `severity: P1`
      - `msgid: "The destination you provided is not a full refname (i.e.,\\nstarting with \\\"refs/\\\"). We tried to guess what you meant by:\\n\\n- Looking for a ref that matches '%s' on the remote side.\\n- Checking if the <src> being pushed ('%s')\\n  is a ref in \\\"refs/{heads,tags}/\\\". If so we add a corresponding\\n  refs/{heads,tags}/ prefix on the remote side.\\n\\nNeither worked, so we gave up. You must fully qualify the ref."`
      - `msgstr: "您提供的目的地不是完整的引用名稱（即以「refs/」開頭）。\\n我們覺得您可能想要：\\n\\n- 在遠端查詢符合「%s」的引用。\\n- 檢查要推送的 <src>（「%s」）是不是在「refs/{heads,tags}/」中的引用。\\n  如果是，我們會在對應的遠端新增 refs/{heads,tags}/ 前綴。\\n\\n由於這些猜測都不正確，我們放棄了。您必須給出完整引用。"`
      - `suggest_msgstr: "您提供的目的地不是完整的引用名稱（即以「refs/」開頭）。\\n我們試過用下列方式猜測您的意思：\\n\\n- 在遠端尋找符合「%s」的引用。\\n- 檢查要推送的 <src>（「%s」）是不是「refs/{heads,tags}/」裡的引用。\\n  如果是，就在遠端補上對應的 refs/{heads,tags}/ 前綴。\\n\\n兩種猜測都沒有成功，因此放棄。您必須給出完整的引用名稱。"`

  32. "working-tree-encoding" is the attribute name the user must set.
      Translating it as "工作區編碼" removes that name. Source: "Please use UTF-%.*s
      as working-tree-encoding."
      - `severity: P1`
      - `msgid: "The file '%s' contains a byte order mark (BOM). Please use UTF-%.*s as working-tree-encoding."`
      - `msgstr: "檔案「%s」包含位元組順序標記（BOM）。請使用 UTF-%.*s 作為工作區編碼。"`
      - `suggest_msgstr: "檔案「%s」包含位元組順序標記（BOM）。請將 working-tree-encoding 設為 UTF-%.*s。"`

  33. The attribute name "working-tree-encoding" is omitted, the English word
      "or" is left untranslated, and "字節序" does not match the "位元組" used in the
      same sentence. Source: "Please use UTF-%sBE or UTF-%sLE (depending on the
      byte order) as working-tree-encoding." Translation: "請使用 UTF-%sBE or
      UTF-%sLE（取決於字節序）作為工作區編碼。"
      - `severity: P1`
      - `msgid: "The file '%s' is missing a byte order mark (BOM). Please use UTF-%sBE or UTF-%sLE (depending on the byte order) as working-tree-encoding."`
      - `msgstr: "檔案「%s」缺少一個位元組順序標記（BOM）。請使用 UTF-%sBE or UTF-%sLE（取決於字節序）作為工作區編碼。"`
      - `suggest_msgstr: "檔案「%s」缺少位元組順序標記（BOM）。請依位元組順序，將 working-tree-encoding 設為 UTF-%sBE 或 UTF-%sLE。"`

  34. In this pack-objects progress line, "delta" counts delta objects and
      "from" counts source packs. Both are mistranslated. Source: "pack-reused
      %<PRIu32> (from %<PRIuMAX>)" and "(delta %<PRIu32>)". Translation: "（差異
      %<PRIu32>）" and "重用包 %<PRIu32>（總共 %<PRIuMAX>）".
      - `severity: P1`
      - `msgid: "Total %<PRIu32> (delta %<PRIu32>), reused %<PRIu32> (delta %<PRIu32>), pack-reused %<PRIu32> (from %<PRIuMAX>)"`
      - `msgstr: "總共 %<PRIu32>（差異 %<PRIu32>），復用 %<PRIu32>（差異 %<PRIu32>），重用包 %<PRIu32>（總共 %<PRIuMAX>）"`
      - `suggest_msgstr: "總共 %<PRIu32>（增量 %<PRIu32>），復用 %<PRIu32>（增量 %<PRIu32>），從封裝重用 %<PRIu32>（來自 %<PRIuMAX> 個封裝）"`

  35. "amend" is translated as "修補" (patch). Source: "You asked to amend the
      most recent commit". Translation: "您要修補最近的提交".
      - `severity: P1`
      - `msgid: "You asked to amend the most recent commit, but doing so would make\\nit empty. You can repeat your command with --allow-empty, or you can\\nremove the commit entirely with \\\"git reset HEAD^\\\".\\n"`
      - `msgstr: "您要修補最近的提交，但這麼做會讓它成為空提交。您可以重複您的指令並帶上\\n--allow-empty 選項，或者您可用指令「git reset HEAD^」整個刪除該提交。\\n"`
      - `suggest_msgstr: "您要修正最近的提交，但這麼做會讓它成為空提交。您可以重複您的指令並帶上\\n--allow-empty 選項，或者您可用指令「git reset HEAD^」整個刪除該提交。\\n"`

  36. "處" means places, not commits. Source: "have %d and %d different commits
      each, respectively." Translation: "分別有 %d 和 %d 處不同的提交。"
      - `severity: P1`
      - `msgid: "Your branch and '%s' have diverged,\\nand have %d and %d different commit each, respectively.\\n"`
      - `msgid_plural: "Your branch and '%s' have diverged,\\nand have %d and %d different commits each, respectively.\\n"`
      - `msgstr: "您的分支和「%s」出現了偏離，\\n並且分別有 %d 和 %d 處不同的提交。\\n"`
      - `suggest_msgstr: "您的分支和「%s」出現了偏離，\\n並且分別有 %d 個和 %d 個不同的提交。\\n"`

  37. In the rebase todo help, "label" is a temporary rebase label but is
      translated as "標籤" (tag), and "stop for amending" is "暫停以便修補". "log
      message" is also "日誌訊息" instead of the usual "提交說明".
      - `severity: P1`
      - `msgid: "\\nCommands:\\np, pick <commit> = use commit\\nr, reword <commit> = use commit, but edit the commit message\\ne, edit <commit> = use commit, but stop for amending\\ns, squash <commit> = use commit, but meld into previous commit\\nf, fixup [-C | -c] <commit> = like \\\"squash\\\" but keep only the previous\\n                   commit's log message, unless -C is used, in which case\\n                   keep only this commit's message; -c is same as -C but\\n                   opens the editor\\nx, exec <command> = run command (the rest of the line) using shell\\nb, break = stop here (continue rebase later with 'git rebase --continue')\\nd, drop <commit> = remove commit\\nl, label <label> = label current HEAD with a name\\nt, reset <label> = reset HEAD to a label\\nm, merge [-C <commit> | -c <commit>] <label> [# <oneline>]\\n        create a merge commit using the original merge commit's\\n        message (or the oneline, if no original merge commit was\\n        specified); use -c <commit> to reword the commit message\\nu, update-ref <ref> = track a placeholder for the <ref> to be updated\\n                      to this position in the new commits. The <ref> is\\n                      updated at the end of the rebase\\n\\nThese lines can be re-ordered; they are executed from top to bottom.\\n"`
      - `msgstr: "\\n命令：\\np, pick <提交> = 使用提交\\nr, reword <提交> = 使用提交，但改寫提交說明\\ne, edit <提交> = 使用提交，然後暫停以便修補\\ns, squash <提交> = 使用提交，但融合至上個提交\\nf, fixup [-C | -c] <提交> = 跟「squash」相似，但除非傳入 -C，\\n                   否則只保留上一個提交的日誌訊息。傳入 -C 表示只保留這個\\n                   提交的訊息；傳入 -c 與 -C 功能相同，但會開啟編輯器\\nx, exec <命令> = 使用 shell 執行命令（這一列的剩餘部分）\\nb, break = 在此停止（使用「git rebase --continue」繼續重定基底）\\nd, drop <提交> = 移除提交\\nl, label <標籤> = 為目前 HEAD 打上指定名字標籤\\nt, reset <標籤> = 重設 HEAD 到指定標籤\\nm, merge [-C <commit> | -c <commit>] <label> [# <oneline>]\\n        建立一個合併提交，並使用原始的合併提交說明（如果沒有指定\\n        原始提交，則使用 <oneline> 作為提交說明）。\\n        使用 -c <commit> 編輯提交說明。\\nu, update-ref <ref> = 為 <ref> 引用設立佔位符號，\\n                      以將這個引用更新為此處的新提交。\\n                      <ref> 會在重定基底後更新。\\n\\n可以對這些列重新排序，執行順序由上到下。\\n"`
      - `suggest_msgstr: "\\n命令：\\np, pick <提交> = 使用提交\\nr, reword <提交> = 使用提交，但改寫提交說明\\ne, edit <提交> = 使用提交，然後暫停以便修正\\ns, squash <提交> = 使用提交，但融合至上個提交\\nf, fixup [-C | -c] <提交> = 跟「squash」相似，但除非傳入 -C，\\n                   否則只保留上一個提交的提交說明。傳入 -C 表示只保留這個\\n                   提交的說明；傳入 -c 與 -C 功能相同，但會開啟編輯器\\nx, exec <命令> = 使用 shell 執行命令（這一列的剩餘部分）\\nb, break = 在此停止（使用「git rebase --continue」繼續重定基底）\\nd, drop <提交> = 移除提交\\nl, label <標記> = 為目前 HEAD 加上名稱\\nt, reset <標記> = 將 HEAD 重設到指定標記\\nm, merge [-C <commit> | -c <commit>] <label> [# <oneline>]\\n        建立一個合併提交，並使用原始的合併提交說明（如果沒有指定\\n        原始提交，則使用 <oneline> 作為提交說明）。\\n        使用 -c <commit> 編輯提交說明。\\nu, update-ref <ref> = 為 <ref> 引用設立佔位符號，\\n                      以將這個引用更新為此處的新提交。\\n                      <ref> 會在重定基底後更新。\\n\\n可以對這些列重新排序，執行順序由上到下。\\n"`

  38. "ahead/behind values" are numbers, not a range, and "為避免，" is an
      incomplete sentence. Source: "compute the branch ahead/behind values" /
      "You can use '--no-ahead-behind' to avoid this." Translation: "領先/落後範圍" /
      "為避免，您可以使用".
      - `severity: P1`
      - `msgid: "\\nIt took %.2f seconds to compute the branch ahead/behind values.\\nYou can use '--no-ahead-behind' to avoid this.\\n"`
      - `msgstr: "\\n花了 %.2f 秒才計算出分支的領先/落後範圍。\\n為避免，您可以使用「--no-ahead-behind」。\\n"`
      - `suggest_msgstr: "\\n計算分支的領先/落後數值花了 %.2f 秒。\\n可以使用「--no-ahead-behind」避免這項計算。\\n"`

  39. This option description is shared by merge and pull. Adding "合併" makes it
      merge-specific. Source: "abort if fast-forward is not possible".
      Translation: "如果無法快轉就放棄合併".
      - `severity: P1`
      - `msgid: "abort if fast-forward is not possible"`
      - `msgstr: "如果無法快轉就放棄合併"`
      - `suggest_msgstr: "如果無法快轉就中止"`

  40. The sentence repeats "使用" and does not say what '!git' is for. Source:
      "You can use '!git' in the alias to do this". Translation:
      "您可以使用在別名中使用「!git」".
      - `severity: P1`
      - `msgid: "alias '%s' changes environment variables.\\nYou can use '!git' in the alias to do this"`
      - `msgstr: "別名「%s」修改環境變數。您可以使用在別名中\\n使用「!git」"`
      - `suggest_msgstr: "別名「%s」會修改環境變數。\\n您可以在別名中使用「!git」來做到這一點"`

  41. "revision" is translated as "版本" in the message and in the example
      placeholders. Source: "both revision and filename" and "[<revision>...]".
      Translation: "可同時是版本和檔案" and "[<版本>...]".
      - `severity: P1`
      - `msgid: "ambiguous argument '%s': both revision and filename\\nUse '--' to separate paths from revisions, like this:\\n'git <command> [<revision>...] -- [<file>...]'"`
      - `msgstr: "有歧義的引數「%s」：可同時是版本和檔案\\n使用「--」來分隔版本和路徑，例如：\\n「git <命令> [<版本>...] -- [<檔案>...]」"`
      - `suggest_msgstr: "有歧義的引數「%s」：同時對應修訂版和檔案名稱\\n使用「--」分隔路徑與修訂版，像這樣：\\n「git <命令> [<修訂版>...] -- [<檔案>...]」"`

  42. Same "revision"/"版本" error. Source: "unknown revision or path not in the
      working tree" and "[<revision>...]". Translation: "未知的版本" and "[<版本>...]".
      - `severity: P1`
      - `msgid: "ambiguous argument '%s': unknown revision or path not in the working tree.\\nUse '--' to separate paths from revisions, like this:\\n'git <command> [<revision>...] -- [<file>...]'"`
      - `msgstr: "有歧義的引數「%s」：未知的版本或路徑不存在於工作區中。\\n使用「--」來分隔版本和路徑，例如：\\n「git <命令> [<版本>...] -- [<檔案>...]」"`
      - `suggest_msgstr: "有歧義的引數「%s」：未知的修訂版，或路徑不在工作區中。\\n使用「--」分隔路徑與修訂版，像這樣：\\n「git <命令> [<修訂版>...] -- [<檔案>...]」"`

  43. The glossary translates "dirty" as "有異動", not "髒". Source: "on dirty
      working tree". Translation: "對於髒工作區".
      - `severity: P1`
      - `msgid: "append <mark> on dirty working tree (default: \\\"-dirty\\\")"`
      - `msgstr: "對於髒工作區，追加 <標記>（預設值：「-dirty」）"`
      - `suggest_msgstr: "工作區有異動時附加 <標記>（預設：「-dirty」）"`

  44. "ballast character" is a padding byte, not a "stable character". Source:
      "ballast character". Translation: "穩定字元".
      - `severity: P1`
      - `msgid: "ballast character"`
      - `msgstr: "穩定字元"`
      - `suggest_msgstr: "填充字元"`

  45. This error is raised when HEAD does not exist yet, so a revert cannot
      start. Source: "can't revert as initial commit". Translation:
      "無法作為初始提交還原提交", which reads as if the target itself cannot be reverted.
      - `severity: P1`
      - `msgid: "can't revert as initial commit"`
      - `msgstr: "無法作為初始提交還原提交"`
      - `suggest_msgstr: "目前還沒有提交，無法執行還原"`

  46. "amend" is "修補" again. Source: "cannot amend non-existing commit".
      Translation: "無法修補不存在的提交".
      - `severity: P1`
      - `msgid: "cannot amend non-existing commit"`
      - `msgstr: "無法修補不存在的提交"`
      - `suggest_msgstr: "無法修正不存在的提交"`

  47. "packs" are packfiles. Source: "cannot delete packs in a precious-objects
      repo". Translation: "無法刪除珍品版本庫中的封包".
      - `severity: P1`
      - `msgid: "cannot delete packs in a precious-objects repo"`
      - `msgstr: "無法刪除珍品版本庫中的封包"`
      - `suggest_msgstr: "無法刪除珍品版本庫中的封裝"`

  48. "fixup" is the rebase/history fixup operation, not a repair. Source:
      "cannot fixup root commit". Translation: "無法修復根提交".
      - `severity: P1`
      - `msgid: "cannot fixup root commit"`
      - `msgstr: "無法修復根提交"`
      - `suggest_msgstr: "無法對根提交執行 fixup"`

  49. "rev" means revision. Source: "cannot handle more than %d revs."
      Translation: "無法處理 %d 個以上的版本。"
      - `severity: P1`
      - `msgid: "cannot handle more than %d rev."`
      - `msgid_plural: "cannot handle more than %d revs."`
      - `msgstr: "無法處理 %d 個以上的版本。"`
      - `suggest_msgstr: "無法處理超過 %d 個修訂版。"`

  50. "current revision" is not "目前版本". Source: "cannot merge without a current
      revision". Translation: "沒有目前版本無法合併".
      - `severity: P1`
      - `msgid: "cannot merge without a current revision"`
      - `msgstr: "沒有目前版本無法合併"`
      - `suggest_msgstr: "沒有目前的修訂版，無法合併"`

  51. The characters are colored according to the branch; the translation
      colors them onto the branch. Source: "color '*!+-' corresponding to the
      branch". Translation: "著色「*!+-」到相應的分支".
      - `severity: P1`
      - `msgid: "color '*!+-' corresponding to the branch"`
      - `msgstr: "著色「*!+-」到相應的分支"`
      - `suggest_msgstr: "依對應的分支狀態為「*!+-」著色"`

  52. "author line" is the author header line, not an author message. Source:
      "has malformed author line". Translation: "有格式錯誤的作者訊息".
      - `severity: P1`
      - `msgid: "commit '%s' has malformed author line"`
      - `msgstr: "提交「%s」有格式錯誤的作者訊息"`
      - `suggest_msgstr: "提交「%s」的作者列格式錯誤"`

  53. "author header" is not "作者訊息". The glossary translates "header" as "標頭".
      Source: "lacks author header". Translation: "缺少作者訊息".
      - `severity: P1`
      - `msgid: "commit '%s' lacks author header"`
      - `msgstr: "提交「%s」缺少作者訊息"`
      - `suggest_msgstr: "提交「%s」缺少作者標頭"`

  54. "authoritative upstream" means this repository is the authority for
      itself, not the official upstream. Source: "Assuming this repository is
      its own authoritative upstream." Translation: "假定這個版本庫是其自身的官方上游。"
      - `severity: P1`
      - `msgid: "could not look up configuration '%s'. Assuming this repository is its own authoritative upstream."`
      - `msgstr: "找不到「%s」組態項目。假定這個版本庫是其自身的官方上游。"`
      - `suggest_msgstr: "找不到「%s」組態項目。假定這個版本庫本身就是權威上游。"`

  55. "bad term" is the bisect term stored for the bad/new side, not a
      description of the post-change state. Source: "could not read bad term
      from file '%s'". Translation: "讀取代表變更後狀態的標記名稱".
      - `severity: P1`
      - `msgid: "could not read bad term from file '%s'"`
      - `msgstr: "無法從檔案「%s」讀取代表變更後狀態的標記名稱"`
      - `suggest_msgstr: "無法從檔案「%s」讀取 bad 詞彙"`

  56. Same over-translation for the good/old bisect term. Source: "could not
      read good term from file '%s'". Translation: "讀取代表變更前狀態的標記名稱".
      - `severity: P1`
      - `msgid: "could not read good term from file '%s'"`
      - `msgstr: "無法從檔案「%s」讀取代表變更前狀態的標記名稱"`
      - `suggest_msgstr: "無法從檔案「%s」讀取 good 詞彙"`

  57. "blob mode" is the tree entry mode, not an attribute. Source: "has blob
      mode, but is not a blob". Translation: "具有資料物件的屬性，但不是一個資料物件".
      - `severity: P1`
      - `msgid: "entry '%s' in tree %s has blob mode, but is not a blob"`
      - `msgstr: "樹 %2$s 中的條目「%1$s」具有資料物件的屬性，但不是一個資料物件"`
      - `suggest_msgstr: "樹狀物件 %2$s 中的條目「%1$s」具有資料物件模式，但不是資料物件"`

  58. "tree mode" is likewise a mode. Source: "has tree mode, but is not a
      tree". Translation: "具有樹的屬性，但不是一個樹狀物件".
      - `severity: P1`
      - `msgid: "entry '%s' in tree %s has tree mode, but is not a tree"`
      - `msgstr: "樹 %2$s 中的條目「%1$s」具有樹的屬性，但不是一個樹狀物件"`
      - `suggest_msgstr: "樹狀物件 %2$s 中的條目「%1$s」具有樹狀物件模式，但不是樹狀物件"`

  59. A color "slot" is not a field (欄位). Source: "find the color configured:
      slot [<default>]". Translation: "獲得設定的顏色：欄位 [<預設值>]".
      - `severity: P1`
      - `msgid: "find the color configured: slot [<default>]"`
      - `msgstr: "獲得設定的顏色：欄位 [<預設值>]"`
      - `suggest_msgstr: "查詢已設定的顏色：顏色槽 [<預設值>]"`

  60. Same "slot"/"欄位" error. Source: "find the color setting: slot
      [<stdout-is-tty>]". Translation: "獲得顏色組態：欄位 [<stdout-is-tty>]".
      - `severity: P1`
      - `msgid: "find the color setting: slot [<stdout-is-tty>]"`
      - `msgstr: "獲得顏色組態：欄位 [<stdout-is-tty>]"`
      - `suggest_msgstr: "查詢顏色設定：顏色槽 [<stdout-is-tty>]"`

  61. The regex must match every line of the change. Source: "ignore changes
      whose all lines match <regex>". Translation: "忽略整列符合 <regex> 的變更", which
      reads as changes that match one whole line.
      - `severity: P1`
      - `msgid: "ignore changes whose all lines match <regex>"`
      - `msgstr: "忽略整列符合 <regex> 的變更"`
      - `suggest_msgstr: "忽略所有列都符合 <regex> 的變更"`

  62. This sequencer label is not a Git tag. Source: "illegal label name:
      '%.*s'". Translation: "非法的標籤名稱：「%.*s」".
      - `severity: P1`
      - `msgid: "illegal label name: '%.*s'"`
      - `msgstr: "非法的標籤名稱：「%.*s」"`
      - `suggest_msgstr: "無效的標記名稱：「%.*s」"`

  63. "do not fetch any tag at all" is ambiguous as "不抓取所有標籤" (not fetching
      every tag). Source: "or do not fetch any tag at all (--no-tags)".
      Translation: "或者是完全不抓取所有標籤（--no-tags）".
      - `severity: P1`
      - `msgid: "import all tags and associated objects when fetching\\nor do not fetch any tag at all (--no-tags)"`
      - `msgstr: "抓取時匯入所有的標籤和關聯物件\\n或者是完全不抓取所有標籤（--no-tags）"`
      - `suggest_msgstr: "抓取時匯入所有的標籤和關聯物件\\n或者完全不抓取任何標籤（--no-tags）"`

  64. A path segment is not a hunk/chunk. This file uses "區塊" for hunks and
      chunks. Source: "invalid '..' path segment". Translation: "無效的「..」路徑區塊".
      - `severity: P1`
      - `msgid: "invalid '..' path segment"`
      - `msgstr: "無效的「..」路徑區塊"`
      - `suggest_msgstr: "無效的「..」路徑區段"`

  65. "rev" is a revision. Source: "not a rev '%s'". Translation: "不是一個版本「%s"".
      - `severity: P1`
      - `msgid: "not a rev '%s'"`
      - `msgstr: "不是一個版本「%s」"`
      - `suggest_msgstr: "「%s」不是修訂版"`

  66. "two heads" means two branch heads. "兩個頭" is not meaningful here. Source:
      "not handling anything other than two heads merge." Translation:
      "無法處理兩個頭合併之外的任何動作。"
      - `severity: P1`
      - `msgid: "not handling anything other than two heads merge."`
      - `msgstr: "無法處理兩個頭合併之外的任何動作。"`
      - `suggest_msgstr: "只能處理兩個 HEAD 的合併。"`

  67. "pack %s" is a packfile, not "包". Source: "pack %s too large to consider
      in geometric progression". Translation: "%s 包太大".
      - `severity: P1`
      - `msgid: "pack %s too large to consider in geometric progression"`
      - `msgstr: "%s 包太大，以致無法在等比數列中考慮"`
      - `suggest_msgstr: "封裝 %s 太大，無法納入等比遞增"`

  68. Same "pack"/"包" error. Source: "pack %s too large to roll up".
      Translation: "%s 包太大，以致無法縮合".
      - `severity: P1`
      - `msgid: "pack %s too large to roll up"`
      - `msgstr: "%s 包太大，以致無法縮合"`
      - `suggest_msgstr: "封裝 %s 太大，無法向上合併"`

  69. Same "pack"/"包" error. Source: "pack exceeds maximum allowed size (%s)".
      Translation: "包超過了最大允許大小（%s）".
      - `severity: P1`
      - `msgid: "pack exceeds maximum allowed size (%s)"`
      - `msgstr: "包超過了最大允許大小（%s）"`
      - `suggest_msgstr: "封裝超過允許的大小上限（%s）"`

  70. "Did you mean" is translated as "你在說 ... 嗎" (are you talking about).
      Source: "hint: Did you mean '%.*s:%s' aka '%.*s:./%s'?".
      - `severity: P1`
      - `msgid: "path '%s' exists, but not '%s'\\nhint: Did you mean '%.*s:%s' aka '%.*s:./%s'?"`
      - `msgstr: "「%s」路徑存在，但不是「%s」\\n提示：你在說「%.*s:%s」，即「%.*s:./%s」嗎？"`
      - `suggest_msgstr: "路徑「%s」存在，但不是「%s」\\n提示：您是指「%.*s:%s」，也就是「%.*s:./%s」嗎？"`

  71. "stage %d" is an index stage, and "Did you mean" is again "你在說". Source:
      "not at stage %d" / "hint: Did you mean ':%d:%s'?". Translation: "但不在 %d
      暫存區" / "你在說「:%d:%s」嗎？".
      - `severity: P1`
      - `msgid: "path '%s' is in the index, but not at stage %d\\nhint: Did you mean ':%d:%s'?"`
      - `msgstr: "「%s」路徑在索引，但不在 %d 暫存區\\n提示：你在說「:%d:%s」嗎？"`
      - `suggest_msgstr: "路徑「%s」在索引中，但不在第 %d 階段\\n提示：您是指「:%d:%s」嗎？"`

  72. The check is has_symlink_leading_path(): a leading path component is a
      symbolic link. Source: "pathspec '%s' is beyond a symbolic link".
      Translation: "路徑規格「%s」位於符號連結中" (located inside the symlink).
      - `severity: P1`
      - `msgid: "pathspec '%s' is beyond a symbolic link"`
      - `msgstr: "路徑規格「%s」位於符號連結中"`
      - `suggest_msgstr: "路徑規格「%s」的前置路徑是符號連結"`

  73. The glossary translates "print" as "輸出". "列印" means send to a printer.
      Source: "print <n> lines of each tag message". Translation: "每個標籤訊息列印 <n>
      列".
      - `severity: P1`
      - `msgid: "print <n> lines of each tag message"`
      - `msgstr: "每個標籤訊息列印 <n> 列"`
      - `suggest_msgstr: "輸出每個標籤說明的 <n> 列"`

  74. Same "print"/"列印" error. Source: "print all configuration variable
      names". Translation: "列印所有組態變數名稱".
      - `severity: P1`
      - `msgid: "print all configuration variable names"`
      - `msgstr: "列印所有組態變數名稱"`
      - `suggest_msgstr: "輸出所有組態變數名稱"`

  75. Same "print"/"列印" error. Source: "print empty line between matches from
      different files". Translation: "列印空列".
      - `severity: P1`
      - `msgid: "print empty line between matches from different files"`
      - `msgstr: "在不同檔案的符合項之間列印空列"`
      - `suggest_msgstr: "在不同檔案的符合項之間輸出空列"`

  76. "on remote" is translated as "至" (to). Source: "push destination '%s' on
      remote '%s' has no local tracking branch". Translation:
      "推送目的地「%s」至遠端「%s」沒有本機追蹤分支".
      - `severity: P1`
      - `msgid: "push destination '%s' on remote '%s' has no local tracking branch"`
      - `msgstr: "推送目的地「%s」至遠端「%s」沒有本機追蹤分支"`
      - `suggest_msgstr: "遠端「%2$s」上的推送目的地「%1$s」沒有本機追蹤分支"`

  77. A config includeIf conditional is not a Git reference. Source: "relative
      config include conditionals must come from files". Translation:
      "相對路徑的組態檔案條件引用必須來自於檔案".
      - `severity: P1`
      - `msgid: "relative config include conditionals must come from files"`
      - `msgstr: "相對路徑的組態檔案條件引用必須來自於檔案"`
      - `suggest_msgstr: "相對路徑的條件式組態引入必須來自檔案"`

  78. "config includes" are include directives, not references. Source:
      "relative config includes must come from files". Translation:
      "相對路徑的組態檔案引用必須來自於檔案".
      - `severity: P1`
      - `msgid: "relative config includes must come from files"`
      - `msgstr: "相對路徑的組態檔案引用必須來自於檔案"`
      - `suggest_msgstr: "相對路徑的組態引入必須來自檔案"`

  79. A "v1-only extension" is valid only in repository format version 1. "只支援
      v1 的擴充元件" reads as an extension that supports only v1. Source: "repo
      version is 0, but v1-only extension found:".
      - `severity: P1`
      - `msgid: "repo version is 0, but v1-only extension found:"`
      - `msgid_plural: "repo version is 0, but v1-only extensions found:"`
      - `msgstr: "repo 版本是 0 （v0），但找到只支援 v1 的擴充元件："`
      - `suggest_msgstr: "版本庫格式版本為 0，但找到僅能用於版本 1 的擴充："`

  80. The parallel "a/" message uses "而非", but this one has no equivalent and
      is hard to parse. Source: "show the given destination prefix instead of
      \"b/\"". Translation: "顯示提供的目的地前綴取代「b/」".
      - `severity: P1`
      - `msgid: "show the given destination prefix instead of \\\"b/\\\""`
      - `msgstr: "顯示提供的目的地前綴取代「b/」"`
      - `suggest_msgstr: "顯示指定的目的地前綴，而非「b/」"`

  81. "dirty index" means the index has uncommitted changes. Source: "submodule
      '%s' has dirty index". Translation: "子模組「%s」中有髒索引".
      - `severity: P1`
      - `msgid: "submodule '%s' has dirty index"`
      - `msgstr: "子模組「%s」中有髒索引"`
      - `suggest_msgstr: "子模組「%s」的索引有異動"`

  82. "leading directories" are the parent directories of the path, not "先導目錄"
      (pilot/guide directories). Source: "unable to create leading directories
      of %s".
      - `severity: P1`
      - `msgid: "unable to create leading directories of %s"`
      - `msgstr: "無法為 %s 建立先導目錄"`
      - `suggest_msgstr: "無法建立 %s 的上層目錄"`

  83. "join" here is pthread_join (wait for the thread), not "加入" (join a
      group). Source: "unable to join lazy_name thread: %s". Translation: "無法加入
      lazy_name 執行緒：%s".
      - `severity: P1`
      - `msgid: "unable to join lazy_name thread: %s"`
      - `msgstr: "無法加入 lazy_name 執行緒：%s"`
      - `suggest_msgstr: "無法等待 lazy_name 執行緒結束：%s"`

  84. "revision" is again "版本". Source: "unable to resolve revision: %s".
      Translation: "無法解析版本：%s".
      - `severity: P1`
      - `msgid: "unable to resolve revision: %s"`
      - `msgstr: "無法解析版本：%s"`
      - `suggest_msgstr: "無法解析修訂版：%s"`

  85. "stage entries" are index stages, not staging-area entries. Source:
      "unordered stage entries for '%s'". Translation: "「%s」的未排序暫存條目".
      - `severity: P1`
      - `msgid: "unordered stage entries for '%s'"`
      - `msgstr: "「%s」的未排序暫存條目"`
      - `suggest_msgstr: "「%s」的階段條目未排序"`

  86. "refine" does not mean optimize. Source: "use 'merge-base --fork-point'
      to refine upstream". Translation: "來最佳化上游".
      - `severity: P1`
      - `msgid: "use 'merge-base --fork-point' to refine upstream"`
      - `msgstr: "使用「merge-base --fork-point」來最佳化上游"`
      - `suggest_msgstr: "使用「merge-base --fork-point」來細化上游"`

  87. "with --stdin" is not "攜帶 --stdin" (carry --stdin). Source: "with
      --stdin: input lines are terminated by null bytes". Translation: "攜帶
      --stdin：輸入的列以 null 字元終止".
      - `severity: P1`
      - `msgid: "with --stdin: input lines are terminated by null bytes"`
      - `msgstr: "攜帶 --stdin：輸入的列以 null 字元終止"`
      - `suggest_msgstr: "使用 --stdin 時，輸入列以 null 位元組結尾"`

  88. The glossary distinguishes "working directory" (工作目錄) from "working tree"
      (工作區). Source: "discard changes in working directory". Translation:
      "捨棄工作區的改動".
      - `severity: P2`
      - `msgid: "  (use \\\"git restore <file>...\\\" to discard changes in working directory)"`
      - `msgstr: "  （使用「git restore <檔案>...」捨棄工作區的改動）"`
      - `suggest_msgstr: "   （使用「git restore <檔案>...」捨棄工作目錄中的變更）"`

  89. The glossary translates "body" as "內文". "本文" means "this text". Source:
      "%d bytes of body are still expected". Translation: "仍應收到 %d 位元組的本文".
      - `severity: P2`
      - `msgid: "%d bytes of body are still expected"`
      - `msgstr: "仍應收到 %d 位元組的本文"`
      - `suggest_msgstr: "仍應收到 %d 位元組的內文"`

  90. The same sentence uses both "指令" and "命令" for "command". Source: "Use
      'git <command> -- <path>...'". Translation: "使用指令「git <命令> -- <路徑>..."".
      - `severity: P2`
      - `msgid: "%s: no such path in the working tree.\\nUse 'git <command> -- <path>...' to specify paths that do not exist locally."`
      - `msgstr: "%s：工作區中無此路徑。\\n使用指令「git <命令> -- <路徑>...」來指定本機不存在的路徑。"`
      - `suggest_msgstr: "%s：工作區中無此路徑。\\n使用「git <命令> -- <路徑>...」來指定本機不存在的路徑。"`

  91. The word order follows the English too closely. Source: "failed to close
      pipe to '%s'". Translation: "無法關閉管道至「%s"".
      - `severity: P2`
      - `msgid: "(%s) failed to close pipe to '%s'"`
      - `msgstr: "(%s) 無法關閉管道至「%s」"`
      - `suggest_msgstr: "(%s) 無法關閉通往「%s」的管道"`

  92. The glossary translates "fetch" as "抓取". Source: "Cannot fetch both %s
      and %s to %s". Translation: "無法同時取得 %s 和 %s 至 %s".
      - `severity: P2`
      - `msgid: "Cannot fetch both %s and %s to %s"`
      - `msgstr: "無法同時取得 %s 和 %s 至 %s"`
      - `suggest_msgstr: "無法同時將 %s 和 %s 抓取到 %s"`

  93. The glossary translates "reflog" as "引用日誌", and "沒有「%s」的引用日誌" elsewhere
      in this file uses that term. Source: "Manage reflog information".
      Translation: "管理 reflog 資訊".
      - `severity: P2`
      - `msgid: "Manage reflog information"`
      - `msgstr: "管理 reflog 資訊"`
      - `suggest_msgstr: "管理引用日誌資訊"`

  94. "fetch refspec" uses "取得" instead of "抓取". Source: "Not updating
      non-default fetch refspec". Translation: "沒有更新非預設的取得引用規格".
      - `severity: P2`
      - `msgid: "Not updating non-default fetch refspec\\n\\t%s\\n\\tPlease update the configuration manually if necessary."`
      - `msgstr: "沒有更新非預設的取得引用規格\\n\\t%s\\n\\t如果必要請手動更新組態。"`
      - `suggest_msgstr: "沒有更新非預設的抓取引用規格\\n\\t%s\\n\\t如果必要請手動更新組態。"`

  95. "fetching" is "取得". Source: "Options related to fetching". Translation:
      "和取得相關的選項".
      - `severity: P2`
      - `msgid: "Options related to fetching"`
      - `msgstr: "和取得相關的選項"`
      - `suggest_msgstr: "和抓取相關的選項"`

  96. There is an ideographic space after "執行", and "See" is rendered as "執行"
      while the command itself is what one consults. Source: "See 'git help
      <command>' to read about a specific subcommand". Translation: "執行　「git
      help <command>」來檢視特定子指令".
      - `severity: P2`
      - `msgid: "See 'git help <command>' to read about a specific subcommand"`
      - `msgstr: "執行\u3000「git help <command>」來檢視特定子指令"`
      - `suggest_msgstr: "請參閱「git help <command>」以閱讀特定子命令的說明"`

  97. The word order makes the commit sound as if it is located at the path.
      Source: "Submodule in commit %s at path: '%s'". Translation: "%s
      提交位於路徑：「%s」的子模組".
      - `severity: P2`
      - `msgid: "Submodule in commit %s at path: '%s' collides with a submodule named the same. Skipping it."`
      - `msgstr: "%s 提交位於路徑：「%s」的子模組與同名的子模組衝突。略過。"`
      - `suggest_msgstr: "提交 %s 中、路徑「%s」的子模組與另一個同名子模組衝突。已略過。"`

  98. Both "fetch" verbs are "取得". Source: "Unable to fetch in submodule path
      '%s'; trying to directly fetch %s:".
      - `severity: P2`
      - `msgid: "Unable to fetch in submodule path '%s'; trying to directly fetch %s:"`
      - `msgstr: "無法在子模組路徑「%s」中取得。嘗試直接取得 %s："`
      - `suggest_msgstr: "無法在子模組路徑「%s」中抓取。嘗試直接抓取 %s："`

  99. "fetched" is "取得到". Source: "no such ref was fetched". Translation:
      "沒有取得到這個引用".
      - `severity: P2`
      - `msgid: "Your configuration specifies to merge with the ref '%s'\\nfrom the remote, but no such ref was fetched."`
      - `msgstr: "您的組態中指定要合併遠端的引用「%s」，\\n但是沒有取得到這個引用。"`
      - `suggest_msgstr: "您的組態中指定要合併遠端的引用「%s」，\\n但是沒有抓取到這個引用。"`

  100. "previous commit" is translated as "父提交", while this file normally uses
       "親代" for "parent" and the English does not say "parent". Source: "cannot
       '%s' without a previous commit". Translation: "沒有父提交的情況下無法「%s"".
       - `severity: P2`
       - `msgid: "cannot '%s' without a previous commit"`
       - `msgstr: "沒有父提交的情況下無法「%s」"`
       - `suggest_msgstr: "沒有先前的提交時，無法「%s」"`

  101. "fetching" is "取得". Source: "default for recursive fetching of
       submodules". Translation: "遞迴取得子模組的預設值".
       - `severity: P2`
       - `msgid: "default for recursive fetching of submodules (lower priority than config files)"`
       - `msgstr: "遞迴取得子模組的預設值（比組態檔案優先度低）"`
       - `suggest_msgstr: "遞迴抓取子模組的預設值（比組態檔案優先度低）"`

  102. "來回" is written "來迴". Source: "encoding '%s' from %s to %s and back is
       not the same". Translation: "來迴轉換不一致".
       - `severity: P2`
       - `msgid: "encoding '%s' from %s to %s and back is not the same"`
       - `msgstr: "將「%s」的編碼從 %s 到 %s 來迴轉換不一致"`
       - `suggest_msgstr: "將「%s」從 %s 編碼到 %s 再轉回後，結果並不相同"`

  103. The word order is hard to read. Source: "failed to expand user dir in:
       '%s'". Translation: "無法展開使用者目錄於：「%s"".
       - `severity: P2`
       - `msgid: "failed to expand user dir in: '%s'"`
       - `msgstr: "無法展開使用者目錄於：「%s」"`
       - `suggest_msgstr: "無法展開「%s」中的使用者目錄"`

  104. The glossary translates "signature" as "簽章". A detached signature is not
       "分離式簽名". Source: "failed writing detached signature to '%s'".
       - `severity: P2`
       - `msgid: "failed writing detached signature to '%s'"`
       - `msgstr: "無法將分離式簽名寫入「%s」"`
       - `suggest_msgstr: "無法將分離式簽章寫入「%s」"`

  105. "carrier-return" is a carriage return, not the Enter key. Source:
       "ignore carrier-return at the end of line". Translation:
       "忽略列尾的Enter符（CR）".
       - `severity: P2`
       - `msgid: "ignore carrier-return at the end of line"`
       - `msgstr: "忽略列尾的Enter符（CR）"`
       - `suggest_msgstr: "忽略列尾的歸位字元（CR）"`

  106. A cruft tip is a commit tip, and here the supplied value is not a valid
       object ID. Source: "invalid extra cruft tip: '%s'". Translation:
       "額外指定要保留的廢棄物件 ID 無效：「%s」", which calls that tip the ID of an object to
       keep.
       - `severity: P2`
       - `msgid: "invalid extra cruft tip: '%s'"`
       - `msgstr: "額外指定要保留的廢棄物件 ID 無效：「%s」"`
       - `suggest_msgstr: "額外指定的廢棄物件末端無效：「%s」"`

  107. The glossary translates "offset" as "偏移". "位元位移" reads as a bit shift.
       Source: "stores a 64-bit offset, but off_t is too small". Translation:
       "會儲存一個 64 位元位移".
       - `severity: P2`
       - `msgid: "multi-pack-index stores a 64-bit offset, but off_t is too small"`
       - `msgstr: "跨封裝檔案索引會儲存一個 64 位元位移，但是 off_t 太小"`
       - `suggest_msgstr: "跨封裝檔案索引會儲存 64 位元偏移量，但是 off_t 太小"`

  108. The same file translates the escape character as "跳脫字元", but this string
       uses the mainland term "轉義". Source: "must escape char in
       sub-filter-spec: '%c'". Translation: "必須對 sub-filter-spec 中的字元進行轉義".
       - `severity: P2`
       - `msgid: "must escape char in sub-filter-spec: '%c'"`
       - `msgstr: "必須對 sub-filter-spec 中的字元進行轉義：「%c」"`
       - `suggest_msgstr: "必須跳脫 sub-filter-spec 中的字元：「%c」"`

  109. "offset" is "位移量" instead of "偏移量". Source: "offset before end of
       packfile (broken .idx?)".
       - `severity: P2`
       - `msgid: "offset before end of packfile (broken .idx?)"`
       - `msgstr: "位移量在封裝檔案結束之前（損壞的 .idx？）"`
       - `suggest_msgstr: "偏移量在封裝檔案結束之前（損壞的 .idx？）"`

  110. Same "offset"/"位移量" term. Source: "offset before start of pack index for
       %s (corrupt index?)".
       - `severity: P2`
       - `msgid: "offset before start of pack index for %s (corrupt index?)"`
       - `msgstr: "位移量在 %s 的封裝檔案索引開始之前（損壞的索引？）"`
       - `suggest_msgstr: "偏移量在 %s 的封裝檔案索引開始之前（損壞的索引？）"`

  111. Same "offset"/"位移量" term. Source: "offset beyond end of pack index for
       %s (truncated index?)".
       - `severity: P2`
       - `msgid: "offset beyond end of pack index for %s (truncated index?)"`
       - `msgstr: "位移量越過了 %s 的封裝檔案索引的結尾（被截斷的索引？）"`
       - `suggest_msgstr: "偏移量越過了 %s 的封裝檔案索引的結尾（被截斷的索引？）"`

  112. "parent" is "父提交" here, while "cannot parse parent commit" in this same
       update uses the glossary term "親代". Source: "parent %s of commit %s".
       Translation: "提交 %2$s 的父提交 %1$s".
       - `severity: P2`
       - `msgid: "parent %s of commit %s is outside the revision range"`
       - `msgstr: "提交 %2$s 的父提交 %1$s 不在修訂版範圍內"`
       - `suggest_msgstr: "提交 %2$s 的親代 %1$s 不在修訂版範圍內"`

  113. "既不存在磁碟" is missing "於". Source: "neither on disk nor in the index".
       Translation: "既不存在磁碟，也不存在索引".
       - `severity: P2`
       - `msgid: "path '%s' does not exist (neither on disk nor in the index)"`
       - `msgstr: "「%s」路徑不存在（既不存在磁碟，也不存在索引）"`
       - `suggest_msgstr: "路徑「%s」不存在（磁碟上和索引中都沒有）"`

  114. "trailer command" leaves the glossary term untranslated. Source:
       "running trailer command '%s' failed". Translation: "執行 trailer
       指令「%s」失敗".
       - `severity: P2`
       - `msgid: "running trailer command '%s' failed"`
       - `msgstr: "執行 trailer 指令「%s」失敗"`
       - `suggest_msgstr: "執行結尾資訊命令「%s」失敗"`

  115. "function" in Traditional Chinese software text is "函式", not "函數".
       Source: "show a line with the function name before matches".
       Translation: "顯示一列函數名".
       - `severity: P2`
       - `msgid: "show a line with the function name before matches"`
       - `msgstr: "在符合的前面顯示一列函數名"`
       - `suggest_msgstr: "在符合項前面顯示一列函式名稱"`

  116. "stash" is "貯存"; "貯存區" adds "區" and is easy to confuse with "暫存區" (the
       staging area). Source: "show stash information". Translation: "顯示貯存區資訊".
       - `severity: P2`
       - `msgid: "show stash information"`
       - `msgstr: "顯示貯存區資訊"`
       - `suggest_msgstr: "顯示貯存資訊"`

  117. "gpg signature" uses "簽名" instead of "簽章". Source: "the original commit
       '%s' has a gpg signature". Translation: "中有一個 gpg 簽名".
       - `severity: P2`
       - `msgid: "the original commit '%s' has a gpg signature"`
       - `msgstr: "原始提交「%s」中有一個 gpg 簽名"`
       - `suggest_msgstr: "原始提交「%s」有 GPG 簽章"`

  118. The sentence is ungrammatical. Source: "too many arguments given outside
       repository". Translation: "版本庫外執行提供了太多的引數".
       - `severity: P2`
       - `msgid: "too many arguments given outside repository"`
       - `msgstr: "版本庫外執行提供了太多的引數"`
       - `suggest_msgstr: "在版本庫外指定了太多引數"`

  119. "signature file" uses "簽名" instead of "簽章". Source: "unable to read
       signature file '%s'". Translation: "無法讀取簽名檔案「%s"".
       - `severity: P2`
       - `msgid: "unable to read signature file '%s'"`
       - `msgstr: "無法讀取簽名檔案「%s」"`
       - `suggest_msgstr: "無法讀取簽章檔案「%s」"`

  120. The glossary translates "redirect" as "重新導向". "重定向" is the mainland
       term. Source: "unable to update url base from redirection". Translation:
       "無法更新重定向的 url base".
       - `severity: P2`
       - `msgid: "unable to update url base from redirection:\\n  asked for: %s\\n   redirect: %s"`
       - `msgstr: "無法更新重定向的 url base：\\n     請求：%s\\n   重定向：%s"`
       - `suggest_msgstr: "無法依重新導向更新 URL 基底：\\n  要求：%s\\n  重新導向：%s"`

  121. "change class" is incomplete as "變更類". Source: "unknown change class
       '%c' in --diff-filter=%s". Translation: "未知的變更類「%1$c"".
       - `severity: P2`
       - `msgid: "unknown change class '%c' in --diff-filter=%s"`
       - `msgstr: "--diff-filter=%2$s 中未知的變更類「%1$c」"`
       - `suggest_msgstr: "--diff-filter=%2$s 中有未知的變更類別「%1$c」"`

  122. The glossary translates "list" as "清單". Source: "unsupported command
       listing type '%s'". Translation: "不支援的命令列表類型「%s"".
       - `severity: P2`
       - `msgid: "unsupported command listing type '%s'"`
       - `msgstr: "不支援的命令列表類型「%s」"`
       - `suggest_msgstr: "不支援的命令清單類型「%s」"`

  123. "有換列" does not say a newline character is present. Source: "url contains
       a newline in its %s component: %s". Translation: "URL 的 %s 部分有換列：%s".
       - `severity: P2`
       - `msgid: "url contains a newline in its %s component: %s"`
       - `msgstr: "URL 的 %s 部分有換列：%s"`
       - `suggest_msgstr: "URL 的 %s 部分包含換列符號：%s"`

  124. "patterns" is left in English and then glossed in parentheses, twice.
       Source: "interpret patterns as cone mode patterns". Translation: "將
       patterns （模式） 解釋為 cone 模式的 patterns".
       - `severity: P2`
       - `msgid: "when used with --rules-file interpret patterns as cone mode patterns"`
       - `msgstr: "與 --rules-file 搭配使用時，將 patterns （模式） 解釋為 cone 模式的 patterns"`
       - `suggest_msgstr: "與 --rules-file 搭配使用時，將模式解釋為 cone 模式"`

