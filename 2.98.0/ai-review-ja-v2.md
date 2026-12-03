🔍 Review Report

  - Review score: 100/100
  - Total entries: 6552
  - Perfect (no issue): 6460
  - With issues: 92

  - Critical (P0): 0
  - Major (P1): 2
  - Minor (P2): 90

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. "fetch updated the current branch head.\\nfast-forwarding your working
       tree from\\ncommit %s."
     - Severity: P1
     - description: 原文「from commit %s」表示起点是 %s（orig_head，旧提交），译文「コミット %s
       まで」变成「到 %s」，把方向译反了。
     - suggest-msgstr: "fetch が現在のブランチの HEAD を更新しました。\\nコミット %s からワークツリーを
       fast-forward しています。"

  2. "include ignore files"
     - Severity: P1
     - description: Meaning error: this is the stash --all option ('include
       ignore files' = include ignored files), not 'ignore-files'. Elsewhere
       the file renders 'ignored files' as '無視されたファイル'; use that here.
     - suggest-msgstr: "無視されたファイルを含める"

  3. " (status not queried)"
     - Severity: P2
     - description: 「未問い合わせ」は不自然な造語です。状態を表す「未確認」にすると自然です。
     - suggest-msgstr: " (ステータス未確認)"

  4. " ... and %d more.\\n"
     - Severity: P2
     - description: 「他 %d 個」は語順が不自然です。「ほか %d 個」とすると自然な日本語になります。
     - suggest-msgstr: " ... ほか %d 個。\\n"

  5. " skipped"
     - Severity: P2
     - description: 同じ列に並ぶ「 tracked」→「 追跡中」、「 new (...)」→「 新規 (...)」、「 stale
       (...)」→「 古い (...)」が状態を表すのに対し、「 スキップ」は動作の体言止めで不統一です。「
       スキップ済み」として状態を示す形に揃えてください。
     - suggest-msgstr: " スキップ済み"

  6. "%d bytes of body are still expected"
     - Severity: P2
     - description: 受動態の直訳で不自然です。「本文がまだ %d バイト必要です」と能動的に表現すると分かりやすくなります。
     - suggest-msgstr: "本文がまだ %d バイト必要です"

  7. "%s exists and is not a directory"
     - Severity: P2
     - description: 「存在し、ディレクトリではありません」は接続が不自然です。逆接の「存在しますが、ディレクトリではありません」が適切です。
     - suggest-msgstr: "%s は存在しますが、ディレクトリではありません"

  8. "%s: patch does not apply"
     - Severity: P2
     - description: 「適用されません」は「（意図的に）適用しない」とも読めます。ファイル内では「適用できません」が一般的（12
       箇所）なので、併せて「パッチが適用できません」とするのが明確です。
     - suggest-msgstr: "%s: パッチが適用できません"

  9. "%sAuthor:    %.*s <%.*s>"
     - Severity: P2
     - description: 「author」はファイル全体で「作者」と訳されています（26
       箇所）。ここだけ「作成者」となっており用語が不統一です。「作者」に揃えてください（「Committer:」は「コミッター :」で統一済み）。
     - suggest-msgstr: "%s作者 :    %.*s <%.*s>"

  10. "'%s' appears to be a git command, but we were not\\nable to execute it.
        Maybe git-%s is broken?"
      - Severity: P2
      - description: 「可能性がありますか？」は利用者に問い返す形になっており不自然です。原文は推量の疑問文なので、断定の「かもしれません」
        で訳すと自然です。
      - suggest-msgstr: "'%s' は git コマンドのように見えますが、実行できませんでした。\\ngit-%s
        が壊れているかもしれません。"

  11. "'%s' will be removed soon.\\n"
      - Severity: P2
      - description: 「近く削除されます」は語感が不自然です。「まもなく削除されます」が適切です。
      - suggest-msgstr: "'%s' はまもなく削除されます。\\n"

  12. "'crontab' died"
      - Severity: P2
      - description: died
        はプロセスの異常終了を表します。「終了しました」では正常終了と区別できないため「異常終了しました」が正確です。
      - suggest-msgstr: "'crontab' が異常終了しました"

  13. "(not queried)"
      - Severity: P2
      - description: 「未問い合わせ」は不自然な造語です。「(未確認)」とすると自然です。
      - suggest-msgstr: "(未確認)"

  14. "A git directory for '%s' is found locally with remote(s):\\n"
      - Severity: P2
      - description: 「リモート付きでローカルに見つかりました」は語順が不自然です。この直後にリモート一覧が続くため、「ローカルに見つかりま
        した。リモート :」とすると意味が取りやすくなります。
      - suggest-msgstr: "'%s' の git ディレクトリがローカルに見つかりました。リモート :\\n"

  15. "After resolving the conflicts, mark them with\\n\\\"git add/rm
        <pathspec>\\\", then run\\n\\\"git cherry-pick --continue\\\".\\nYou
        can instead skip this commit with \\\"git cherry-pick --skip\\\".\\nTo
        abort and get back to the state before \\\"git cherry-pick\\\",\\nrun
        \\\"git cherry-pick --abort\\\"."
      - Severity: P2
      - description: 「競合をマークし」だと競合そのものを印付けるように読めます。原文は競合を解決済みとして記録する意味なので、「解決済みと
        してマークし」と明確にしてください（ファイル内の他のメッセージでも同表現を使用）。
      - suggest-msgstr: "競合解決後、\\\"git add/rm <パススペック>\\\"
        で解決済みとしてマークし、\\n\\\"git cherry-pick --continue\\\"
        を実行してください。このコミットを\\nスキップするには、代わりに \\\"git cherry-pick --skip\\\"
        を実行してください。\\n中止して \\\"git cherry-pick\\\" 実行前の状態に戻るには、\\n\\\"git
        cherry-pick --abort\\\" を実行してください。"

  16. "After resolving the conflicts, mark them with\\n\\\"git add/rm
        <pathspec>\\\", then run\\n\\\"git revert --continue\\\".\\nYou can
        instead skip this commit with \\\"git revert --skip\\\".\\nTo abort and
        get back to the state before \\\"git revert\\\",\\nrun \\\"git revert
        --abort\\\"."
      - Severity: P2
      - description: 「競合をマークし」だと競合そのものを印付けるように読めます。原文は競合を解決済みとして記録する意味なので、「解決済みと
        してマークし」と明確にしてください。
      - suggest-msgstr: "競合解決後、\\\"git add/rm <パススペック>\\\"
        で解決済みとしてマークし、\\n\\\"git revert --continue\\\"
        を実行してください。このコミットを\\nスキップするには、代わりに \\\"git revert --skip\\\"
        を実行してください。\\n中止して \\\"git revert\\\" 実行前の状態に戻るには、\\n\\\"git revert
        --abort\\\" を実行してください。"

  17. "CONFLICT (modify/delete): %s deleted in %s and modified in %s.  Version
        %s of %s left in tree."
      - Severity: P2
      - description: 「%s バージョン (%s の)」は語順が不自然です。「バージョン %s (%s
        の)」とすると読みやすくなります（プレースホルダの順序は維持）。
      - suggest-msgstr: "競合 (変更/削除): %s は %s で削除され、%s で変更されました。バージョン %s (%s の)
        がツリーに残されています。"

  18. "Cannot rewrite branches: You have unstaged changes."
      - Severity: P2
      - description: 「書き換えできません」は可能表現として不適切です。「書き換えられません」が正しい活用です。
      - suggest-msgstr: "ブランチを書き換えられません : 未ステージの変更があります。"

  19. "Context reduced to (%ld/%ld) to apply fragment at %d"
      - Severity: P2
      - description: 原文の「at %d」は適用位置（行番号）を表します。「フラグメントを %d に適用します」では %d
        が適用先のように読めるため、「行 %d のフラグメントを適用するために…減らしました」とすると正確です。
      - suggest-msgstr: "行 %d のフラグメントを適用するためにコンテキストを (%ld/%ld) に減らしました"

  20. "Dry-OK. Log says:"
      - Severity: P2
      - description: 用語の一貫性: 同じファイル内で dry-run
        は「ドライラン」と訳されているため、「ドライ」ではなく「ドライラン」とする
      - suggest-msgstr: "ドライラン OK。ログ :"

  21. "Dry-Sent %s"
      - Severity: P2
      - description: 用語の一貫性: dry-run は「ドライラン」と訳されており、対になる 'Sent %s' は「送信済み
        %s」のため、それに合わせる
      - suggest-msgstr: "ドライラン送信済み %s"

  22. "Entering '%s'\\n"
      - Severity: P2
      - description: 自然さ: 進行中の状態を表す「入っています」ではなく、これから入る動作を表す「入ります」が適切
      - suggest-msgstr: "'%s' に入ります\\n"

  23. "Fix them up in the work tree, and then use 'git add/rm <file>'\\nas
        appropriate to mark resolution and make a commit."
      - Severity: P2
      - description: 用語の一貫性: 同じファイル内では 'mark resolution' は「解決済みとしてマーク」と訳されている
      - suggest-msgstr: "ワークツリーでそれらを修正し、適切に 'git add/rm <ファイル>'
        を\\n使用して解決済みとしてマークし、コミットしてください。"

  24. "If you intend to update such entries, try one of the following:\\n* Use
        the --sparse option.\\n* Disable or modify the sparsity rules."
      - Severity: P2
      - description: 表記の一貫性: 同じメッセージ内の箇条書きで、片方だけ文末に「。」が付いている
      - suggest-msgstr: "そのようなエントリを更新する場合は、以下のいずれかを試してください :\\n* --sparse
        オプションを使用する。\\n* スパースルールを無効化または変更する。"

  25. "Indexing objects"
      - Severity: P2
      - description: 自然さ: 「〜中」は名詞に直接付けると不自然。「インデックス化中」とする
      - suggest-msgstr: "オブジェクトをインデックス化中"

  26. "Integer value expected refname:lstrip=%s"
      - Severity: P2
      - description: 自然さ: 英語の語順をそのまま写した不自然な文。パラメータ名を主題にした文にする
      - suggest-msgstr: "refname:lstrip=%s には整数値が必要です"

  27. "Integer value expected refname:rstrip=%s"
      - Severity: P2
      - description: 自然さ: 英語の語順をそのまま写した不自然な文。パラメータ名を主題にした文にする
      - suggest-msgstr: "refname:rstrip=%s には整数値が必要です"

  28. "No exact match on refs or tags, searching to describe\\n"
      - Severity: P2
      - description: 自然さ: 「説明するために検索中です」は意味が取りにくい。同じファイル内の 'can describe'
        の訳「説明できる」に合わせる
      - suggest-msgstr: "参照やタグに完全一致するものはありません。説明できるものを検索しています\\n"

  29. "Not a git repository. Use --no-index to compare two paths outside a
        working tree"
      - Severity: P2
      - description: 表記の一貫性: 同じ文言「not a git repository」はファイル内で「git
        リポジトリではありません」(小文字)と訳されている
      - suggest-msgstr: "git リポジトリではありません。ワークツリー外の 2 つのパスを比較するには --no-index
        を使用してください"

  30. "Note: switching to '%s'.\\n\\nYou are in 'detached HEAD' state. You can
        look around, make experimental\\nchanges and commit them, and you can
        discard any commits you make in this\\nstate without impacting any
        branches by switching back to a branch.\\n\\nIf you want to create a
        new branch to retain commits you create, you may\\ndo so (now or later)
        by using -c with the switch command. Example:\\n\\n  git switch -c
        <new-branch-name>\\n\\nOr undo this operation with:\\n\\n  git switch
        -\\n\\nTurn off this advice by setting config variable
        advice.detachedHead to false\\n\\n"
      - Severity: P2
      - description: 文法: 「切り替え戻す」は複合動詞として不自然。「切り替えて戻る」とする
      - suggest-msgstr: "注意 : '%s' に切り替えています。\\n\\nあなたは 'detached HEAD'
        状態にあります。見回したり、実験的な変更を加えて\\nコミットしたりすることができ、この状態で行ったコミットは、ブランチに\\n切り替えて戻るこ
        とで、ブランチに影響を与えずに破棄できます。\\n\\n作成したコミットを保持するために新しいブランチを作成したい場合は、\\nswitch
        コマンドで -c を使用して（今すぐまたは後で）行うことができます。例 :\\n\\n  git switch -c
        <新しいブランチ名>\\n\\nまたは、以下のコマンドでこの操作を元に戻します :\\n\\n  git switch -\\n\\n設定変数
        advice.detachedHead を false に設定すると、このアドバイスは表示されません\\n\\n"

  31. "Only one letter is expected, got '%s'"
      - Severity: P2
      - description: 表記の一貫性: 数字と助数詞の間はファイル内では空白を入れる方針 (「1 つ」など)
      - suggest-msgstr: "1 文字のみが期待されますが、'%s' が入力されました"

  32. "Saved working directory and index state %s"
      - Severity: P2
      - description: 用語の一貫性: working tree はこのファイル内で一貫して「ワークツリー」と訳されている (170
        箇所)。ここも同じ概念
      - suggest-msgstr: "ワークツリーとインデックスの状態 %s を保存しました"

  33. "Send this email reply required"
      - Severity: P2
      - description: 明確さ:
        現在の訳は「送信するには(相手からの)応答が必要」とも読める。対話プロンプトへの回答が必要であることを明確にする
      - suggest-msgstr: "「このメールを送信しますか？」への応答が必要です"

  34. "Stash the changes in a dirty working directory away"
      - Severity: P2
      - description: 用語の一貫性: working tree はこのファイル内で一貫して「ワークツリー」と訳されている (170
        箇所)。ここも同じ概念
      - suggest-msgstr: "ダーティなワークツリーの変更を退避する"

  35. "Updates were rejected because a pushed branch tip is behind its
        remote\\ncounterpart. If you want to integrate the remote changes, use
        'git pull'\\nbefore pushing again.\\nSee the 'Note about fast-forwards'
        in 'git push --help' for details."
      - Severity: P2
      - description: 自然さ: 「リモート対応物」は counterpart の直訳で不自然。「リモート側の対応ブランチ」とする
      - suggest-msgstr: "更新が拒否されました。プッシュされたブランチの先端がリモート側の対応ブランチよりも後方にあるためです。\\nリ
        モートの変更を統合する場合は、再度プッシュする前に 'git pull' を使用してください。\\n詳細は 'git push --help'
        の 'Note about fast-forwards' を参照してください。"

  36. "Updates were rejected because the tip of your current branch is
        behind\\nits remote counterpart. If you want to integrate the remote
        changes,\\nuse 'git pull' before pushing again.\\nSee the 'Note about
        fast-forwards' in 'git push --help' for details."
      - Severity: P2
      - description: 自然さ: 「リモート対応物」は counterpart の直訳で不自然。「リモート側の対応ブランチ」とする
      - suggest-msgstr: "更新が拒否されました。現在のブランチの先端がリモート側の対応ブランチよりも後方にあるためです。\\nリモートの
        変更を統合する場合は、再度プッシュする前に 'git pull' を使用してください。\\n詳細は 'git push --help' の
        'Note about fast-forwards' を参照してください。"

  37. "Warning: commit message did not conform to UTF-8.\\nYou may want to
        amend it after fixing the message, or set the config\\nvariable
        i18n.commitEncoding to the encoding your project uses.\\n"
      - Severity: P2
      - description: 自然さ: 「修正コミットする」は不自然な造語。amend はそのまま用語として残すか「コミットを修正する」とする
      - suggest-msgstr: "警告 : コミットメッセージが UTF-8 に準拠していません。\\nメッセージを修正した後に amend
        するか、設定変数\\ni18n.commitEncoding をプロジェクトが使用するエンコーディングに設定してください。\\n"

  38. "You asked to pull from the remote '%s', but did not specify\\na branch.
        Because this is not the default configured remote\\nfor your current
        branch, you must specify a branch on the command line."
      - Severity: P2
      - description: 自然さ: 「デフォルト設定されたリモート」は不自然。「デフォルトとして設定されたリモート」とする
      - suggest-msgstr: "リモート '%s' からの pull
        を要求しましたが、ブランチが指定されていません。\\nこれは現在のブランチのデフォルトとして設定されたリモートではないため、\\nコマンドライン
        でブランチを指定する必要があります。"

  39. "You need to resolve your current index first"
      - Severity: P2
      - description: 明確さ: 「インデックスを解決する」は意味が取りにくい。未マージ (競合) を解決することを明示する
      - suggest-msgstr: "まず現在のインデックスの競合を解決する必要があります"

  40. "action when quoted CR is found"
      - Severity: P2
      - description: 正確さ: 対象は quoted-printable だけでなく base64
        でエンコードされたメッセージも含む。訳が quoted-printable に限定している
      - suggest-msgstr: "エンコードされたメッセージ内で CR が見つかった場合のアクション"

  41. "ambiguous object name: '%s'"
      - Severity: P2
      - description: 表記の一貫性: 同じ語がファイル内で「曖昧」(8 箇所) と「あいまい」(3 箇所)
        に分かれている。多数派の漢字表記に合わせる
      - suggest-msgstr: "曖昧なオブジェクト名 : '%s'"

  42. "be quiet. implies --no-stat"
      - Severity: P2
      - description: 自然さ: 「含意」は CLI ヘルプとして不自然。「暗黙に指定」と平易にする
      - suggest-msgstr: "静かにする (--no-stat を暗黙に指定)"

  43. "branch '%s' set up to track '%s' by rebasing."
      - Severity: P2
      - description: 文法と意味: 「ブランチをリベースして」はブランチをリベースする動作に読める。by rebasing は追跡方式
        (リベース方式) を表すため「リベース方式で」とする。また「〜が設定しました」は主語と態が不整合
      - suggest-msgstr: "ブランチ '%s' はリベース方式で '%s' を追跡するように設定されました。"

  44. "branch '%s' set up to track '%s'."
      - Severity: P2
      - description: 文法: 「ブランチが〜設定しました」は主語 (ブランチ) と他動詞が不整合。受動態にする
      - suggest-msgstr: "ブランチ '%s' は '%s' を追跡するように設定されました。"

  45. "branch '%s' set up to track:"
      - Severity: P2
      - description: 意味: 原文は「ブランチ %s が (後続の一覧を) 追跡するように設定された」だが、訳は「ブランチ %s
        を追跡するように設定」と主客が逆になっている
      - suggest-msgstr: "ブランチ '%s' は次を追跡するように設定されました :"

  46. "cannot squash %s (%s): its target is not being squashed"
      - Severity: P2
      - description: 原文 "is not being squashed" は進行中の状態を表すが、訳の「されません」(単純未来)
        では理由の説明として不自然。「されていません」として状態を表すのが適切。
      - suggest-msgstr: "%s (%s) を squash できません : その対象が squash されていません"

  47. "could not create temporary %s"
      - Severity: P2
      - description: %s には rebase の merge_dir() ('.git/rebase-merge' というディレクトリ)
        が渡されるため、「一時ファイル」は誤り。ディレクトリを作成するメッセージ。
      - suggest-msgstr: "一時ディレクトリ %s を作成できませんでした"

  48. "could not find committer in commit %s"
      - Severity: P2
      - description: 並列する同種メッセージ (「could not find author in commit %s」等)
        が「見つかりませんでした」と過去形なのに対し、ここだけ現在形で不統一。
      - suggest-msgstr: "コミット %s にコミッターが見つかりませんでした"

  49. "could not finish pack-objects"
      - Severity: P2
      - description: 同じ「could not finish pack-objects ...」の派生メッセージや「could not
        finish '%s'」は「完了できませんでした」と訳されており、「終了できませんでした」は不統一。「finish」は「完了」が適切。
      - suggest-msgstr: "pack-objects を完了できませんでした"

  50. "could not look up configuration '%s'. Assuming this repository is its
        own authoritative upstream."
      - Severity: P2
      - description: 「authoritative
        upstream」を「権威ある上流」と直訳しており不自然。リポジトリ自身を正式な上流とみなす旨を自然に表す。
      - suggest-msgstr: "設定 '%s' を検索できませんでした。このリポジトリが自身の正式な上流であると仮定します。"

  51. "could not set recommended config"
      - Severity: P2
      - description: 「推奨設定を設定」で「設定」が重複しており不自然。「適用」を用いるのが自然。
      - suggest-msgstr: "推奨設定を適用できませんでした"

  52. "describe %s\\n"
      - Severity: P2
      - description: 原文はデバッグ出力で「describe <引数>」(〜を説明する) という動作を表すが、訳「説明
        %s」は名詞句になっており動作が伝わらない。
      - suggest-msgstr: "%s を説明\\n"

  53. "don't expect at least one line of context"
      - Severity: P2
      - description: 数字与量词之间缺少空格，与文件内「1 つ」「1 行」等既有写法不一致。
      - suggest-msgstr: "少なくとも 1 行のコンテキストを期待しない"

  54. "drop reflogs from the current worktree only"
      - Severity: P2
      - description: 「drop」在本文件及同批 #78 中统一译为「破棄」，此处译为「削除」造成同一命令内术语不一致。
      - suggest-msgstr: "現在のワークツリーからのみ reflog を破棄する"

  55. "drop the reflogs of all references"
      - Severity: P2
      - description: 「drop」在本文件及同批 #78 中统一译为「破棄」，此处译为「削除」造成术语不一致。
      - suggest-msgstr: "すべての参照の reflog を破棄する"

  56. "failed to clean index"
      - Severity: P2
      - description: 「クリーンに失敗」作为名词连结生硬，宜用「クリーンアップ」。
      - suggest-msgstr: "インデックスのクリーンアップに失敗しました"

  57. "failed to finish 'git pack-objects' process"
      - Severity: P2
      - description: 「finish」在本文件其他位置（如 #110、#102）统一译为「完了」，此处「終了」不一致。
      - suggest-msgstr: "'git pack-objects' プロセスを完了できませんでした"

  58. "failed to prefetch remotes"
      - Severity: P2
      - description: 「プリ取得」不是通用日语技术词，prefetch 通常译为「プリフェッチ」。
      - suggest-msgstr: "リモートのプリフェッチに失敗しました"

  59. "failed to set extensions.worktreeConfig setting"
      - Severity: P2
      - description: 「設定の設定」重复，宜省略前一个「設定」。
      - suggest-msgstr: "extensions.worktreeConfig の設定に失敗しました"

  60. "git apply: bad git-diff - expected /dev/null, got %s at %s:%d"
      - Severity: P2
      - description: 与并列条目 #195（got %s on line %d → 「%s
        が取得されました」）不一致，此处「got」译成「指定されています」，宜统一为「取得されました」。
      - suggest-msgstr: "git apply: 不正な git-diff - /dev/null が期待されますが、%s
        が取得されました (%s:%d)"

  61. "git show-branch [-a | --all] [-r | --remotes] [--topo-order |
        --date-order]\\n                [--current] [--color[=<when>] |
        --no-color] [--sparse]\\n                [--more=<n> | --list |
        --independent | --merge-base]\\n                [--no-name |
        --sha1-name] [--topics]\\n                [(<rev> | <glob>)...]"
      - Severity: P2
      - description: 占位符 <when> 的独立条目译为「<タイミング>」，此处 usage 却译为「<とき>」，同一占位符不一致。
      - suggest-msgstr: "git show-branch [-a | --all] [-r | --remotes]
        [--topo-order | --date-order]\\n                [--current]
        [--color[=<タイミング>] | --no-color] [--sparse]\\n
        [--more=<n> | --list | --independent | --merge-base]\\n
        [--no-name | --sha1-name] [--topics]\\n                [(<リビジョン> |
        <グロブ>)...]"

  62. "given pattern contains NULL byte (via -f <file>). This is only supported
        with -P under PCRE v2"
      - Severity: P2
      - description: 「PCRE v2 での -P でのみ」连续两个「で」，日语生硬。
      - suggest-msgstr: "指定されたパターンに NULL バイトが含まれています (-f <ファイル> 経由)。これは PCRE v2
        で -P を使用した場合のみサポートされています"

  63. "go to which hunk (<ret> to see more)? "
      - Severity: P2
      - description: 同一 add-patch 内的提问式提示（如 #122「どのハンクに移動しますか？
        」）均使用全角「？」，此处用半角「?」不一致。
      - suggest-msgstr: "どのハンクに移動しますか (<ret> でさらに表示)？ "

  64. "ignoring unmerged: %s"
      - Severity: P2
      - description: The %s is a file path (add-interactive.c), so '未マージ' needs
        a head noun for clarity; add 'ファイル'.
      - suggest-msgstr: "未マージのファイルを無視 : %s"

  65. "just hash any random garbage to create corrupt objects for debugging Git"
      - Severity: P2
      - description: Awkward repetition of 'ために' ('...のために...ために'); use
        'デバッグ用に...するため' for natural flow.
      - suggest-msgstr: "Git のデバッグ用に壊れたオブジェクトを作成するため、任意のランダムなゴミをハッシュする"

  66. "keep non patch brackets in subject"
      - Severity: P2
      - description: '非パッチ括弧' is a non-standard compound and unclear; 'patched
        brackets' are square brackets like [PATCH]. Render as 'パッチ以外の角括弧'.
      - suggest-msgstr: "件名のパッチ以外の角括弧を保持する"

  67. "keep the `--` passed as an arg"
      - Severity: P2
      - description: Broken grammar: '`--` を...渡されたままにする' mixes を with a
        passive modifier. Restructure so the `--` is the object of 保持する.
      - suggest-msgstr: "引数として渡された `--` をそのまま保持する"

  68. "name:filename"
      - Severity: P2
      - description: Stray space before the colon breaks the literal
        'name:filename' syntax that is displayed as the option argument; drop
        the space (and keep the colon-delimited shape). The related message at
        line 6760 keeps 'name:filename' verbatim.
      - suggest-msgstr: "名前:ファイル名"

  69. "no such branch/commit '%s'"
      - Severity: P2
      - description: Placeholder dangles after the predicate. The file's
        convention (e.g. sibling 'no such branch %s' and most messages) puts
        the name before 'はありません'.
      - suggest-msgstr: "そのようなブランチ/コミット '%s' はありません"

  70. "no such ref %s"
      - Severity: P2
      - description: Placeholder dangles after the predicate; put %s before
        'はありません' to match the file's dominant order.
      - suggest-msgstr: "そのような参照 %s はありません"

  71. "no such remote ref %s"
      - Severity: P2
      - description: Placeholder dangles after the predicate; put %s before
        'はありません' to match the file's dominant order.
      - suggest-msgstr: "そのようなリモート参照 %s はありません"

  72. "not a gitdir '%s'"
      - Severity: P2
      - description: Placeholder dangles after the predicate; leading '%s
        は…ではありません' is the file's dominant pattern (cf. 'not a git repository:
        %s' style entries).
      - suggest-msgstr: "'%s' は git ディレクトリではありません"

  73. "not a rev '%s'"
      - Severity: P2
      - description: Placeholder dangles after the predicate; use '%s
        は…ではありません' order like the other 'not a revision' entries.
      - suggest-msgstr: "'%s' はリビジョンではありません"

  74. "not a valid object name %s"
      - Severity: P2
      - description: Placeholder dangles after the predicate and is
        inconsistent with sibling entry "not a valid object name '%s'"; use the
        leading form.
      - suggest-msgstr: "%s は有効なオブジェクト名ではありません"

  75. "only show trees"
      - Severity: P2
      - description: Inconsistent with the file's near-universal 'のみを表示する'
        phrasing (including the adjacent 'only show branches/tags' entries);
        add を.
      - suggest-msgstr: "ツリーのみを表示する"

  76. "path:content"
      - Severity: P2
      - description: Stray space before the colon breaks the literal
        'path:content' argument syntax shown to users; drop the space as done
        for similar colon-delimited argument names.
      - suggest-msgstr: "パス:内容"

  77. "positive value expected %s=%s"
      - Severity: P2
      - description: The key=value specifier trails the predicate. Restructure
        so it leads the sentence, matching the natural phrasing used for the
        '%s' in %%(...) variant.
      - suggest-msgstr: "%s=%s には正の値が必要です"

  78. "positive value expected contents:lines=%s"
      - Severity: P2
      - description: The specifier trails the predicate; put
        'contents:lines=%s' first for natural Japanese order.
      - suggest-msgstr: "contents:lines=%s には正の値が必要です"

  79. "pseudo-merge index out of range (%<PRIu32> >= %<PRIuMAX>)"
      - Severity: P2
      - description: 「疑似マージ」がファイル内の多数派表記と不一致 (擬似→疑似)
      - suggest-msgstr: "疑似マージインデックスが範囲外です (%<PRIu32> >= %<PRIuMAX>)"

  80. "quiet mode"
      - Severity: P2
      - description: 「静音モード」は出力抑制の意味として不自然。「quiet」の既存訳「静かにする」とも不整合
      - suggest-msgstr: "サイレントモード"

  81. "quoted CRLF detected"
      - Severity: P2
      - description: 原文は base64/quoted-printable
        いずれのエンコードでも発生する警告だが、quoted-printable 限定の意味に狭めている
      - suggest-msgstr: "エンコードされた CRLF が検出されました"

  82. "refusing to create/use '%s' in another submodule's git dir. Enabling
        extensions.submodulePathConfig should fix this."
      - Severity: P2
      - description: 「should fix this (これで解決するはず)」を「解決する可能性があります (may)」と弱めて訳している
      - suggest-msgstr: "別のサブモジュールの git ディレクトリ内で '%s'
        を作成/使用することを拒否します。extensions.submodulePathConfig を有効にすると解決するはずです。"

  83. "remote unpack failed: %s"
      - Severity: P2
      - description: unpack の既存訳「展開」と不整合 (「解凍」は伸長の意味で不適切)
      - suggest-msgstr: "リモートの展開に失敗しました : %s"

  84. "show <n> more commits after the common ancestor"
      - Severity: P2
      - description: 「<n> 個多くのコミット」が不自然。more は「さらに」で表す
      - suggest-msgstr: "共通祖先の後にさらに <n> 個のコミットを表示する"

  85. "show origin of config (file, standard input, blob, command line)"
      - Severity: P2
      - description: 設定の読み込み元を指す origin を「起源」とするのは不自然。「出所」が適切
      - suggest-msgstr: "設定の出所を表示する (ファイル、標準入力、blob、コマンドライン)"

  86. "the necessary postimage %s for '%s' cannot be read"
      - Severity: P2
      - description: postimage の既存訳は「変更後イメージ」(preimage は「変更前イメージ」)。「ポストイメージ」は不整合
      - suggest-msgstr: "必要な変更後イメージ %s (対象 '%s') を読み取れません"

  87. "too many pseudo-merges"
      - Severity: P2
      - description: 「疑似マージ」がファイル内の多数派表記と不一致 (擬似→疑似)
      - suggest-msgstr: "疑似マージが多すぎます"

  88. "unable to parse remote unpack status: %s"
      - Severity: P2
      - description: unpack 应统一译为「展開」（文件内 21 处 展開，解凍 仅本组 3 处，且第 27 批已将 remote
        unpack failed 改为展開）
      - suggest-msgstr: "リモートの展開ステータスを解析できません : %s"

  89. "unable to set extensions.relativeWorktrees setting"
      - Severity: P2
      - description: 「設定を設定」重复生硬，setting
        已包含在「extensions.relativeWorktrees」配置键名中，直接用「〜を設定できません」即可
      - suggest-msgstr: "extensions.relativeWorktrees を設定できません"

  90. "unexpected flush packet while reading remote unpack status"
      - Severity: P2
      - description: unpack 应统一译为「展開」（第 27、31 批已改 remote unpack failed /
        status），此处为本组最后一处「解凍」
      - suggest-msgstr: "リモートの展開ステータスの読み取り中に予期しない flush パケットを受信しました"

  91. "value %s for %s not in range [%<PRIdMAX>,%<PRIdMAX>]"
      - Severity: P2
      - description: 「値 %s (%s の)」括号内只剩助词「の」，语法不成立；调换语序为「选项名 の値 值」更自然（zh_CN
        同样采用 %2$s の値 %1$s 语序）
      - suggest-msgstr: "%2$s の値 %1$s が範囲 [%3$<PRIdMAX>,%4$<PRIdMAX>] にありません"

  92. "with --stdin: input lines are terminated by null bytes"
      - Severity: P2
      - description: 同一命令 git update-index 的 -z 帮助已译为「NUL バイト」，此处却用「null
        バイト」；术语应统一为 NUL バイト
      - suggest-msgstr: "--stdin と併用 : 入力行は NUL バイトで終端される"

For full review details, see the report JSON file

