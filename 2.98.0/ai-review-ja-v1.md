🔍 Review Report

  - Review score: 99/100
  - Total entries: 6552
  - Perfect (no issue): 6389
  - With issues: 163

  - Critical (P0): 0
  - Major (P1): 9
  - Minor (P2): 154

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

    1. "%s thread failed to join: %s"
       - Severity: P1
       - description: Mistranslation: 'join' here is pthread_join (waiting for a
         thread to terminate, transport-helper.c:1545), not 'participation'. 参加
         means joining a group/activity and misleads the reader. Use 終了待ち (or
         keep 'join').
       - suggest-msgstr: "%s スレッドの終了待ちに失敗しました : %s"

    2. "CONFLICT (file location): %s renamed to %s in %s, inside a directory that
       was renamed in %s, suggesting it should perhaps be moved to %s."
       - Severity: P1
       - description: Misleading argument labels: the 3rd and 4th %s are the
         sides/branches where the renames happened ('in %s'), but the
         parenthetical labels them 対象 (target) and ディレクトリの名前変更元 (rename source),
         distorting the conflict explanation. The sibling entry 'CONFLICT (file
         location): %s added in %s...' correctly renders 'in %s' as '%s で'. Keep
         placeholder order 1,2,3,4,5.
       - suggest-msgstr: "競合 (ファイル位置): %s が %s に名前変更されました (%s で)。これは %s
         で名前変更されたディレクトリ内にあり、おそらく %s に移動すべきです。"

    3. "Path updated: %s renamed to %s in %s, inside a directory that was renamed
       in %s; moving it to %s."
       - Severity: P1
       - description: Mislabeled arguments: per merge-ort.c, the 3rd %s is
         branch_with_new_path (the branch where the file rename happened) and the
         4th %s is branch_with_dir_rename (the branch where the directory rename
         happened). The labels '対象' (target) and 'ディレクトリの名前変更元' (directory rename
         source) misrepresent both as a target and an old directory name,
         misleading the user about what the values are. The sibling 'added' entry
         correctly renders 'a directory that was renamed in %s' as '%s
         で名前変更されたディレクトリ'; follow that pattern.
       - suggest-msgstr: "パスが更新されました : %s が %s に名前変更されました (ブランチ %s)。これは %s
         で名前変更されたディレクトリ内にあります。%s に移動します。"

    4. "bad numeric config value '%s' for '%s' in file %s: %s"
       - Severity: P1
       - description: Broken output: English 'for' leaked into the translation
         with mismatched quote/parenthesis '(for '%s)', and 'in file %s' is
         untranslated. This renders as garbled mixed-language text. The 'bad
         config line %d in file %s' sibling uses ファイル %s.
       - suggest-msgstr: "数値設定値 '%s' が不正です ('%s'、ファイル %s 内) : %s"

    5. "broken index, expect %s in %s, got %s"
       - Severity: P1
       - description: Argument misassignment: read-cache.c passes base_oid_hex
         (expected OID), base_path (base index file path), actual OID. The
         translation leaves the expected OID dangling after です and presents the
         file path as the expected value ('%s を期待しました'), mislabeling what the
         values mean.
       - suggest-msgstr: "壊れたインデックスです : %s (%s 内) を期待しましたが、%s を取得しました"

    6. "tagged %s %s (%s) in %s"
       - Severity: P1
       - description: Argument misassignment: builtin/fsck.c:440 passes (1)
         printable_type of the tagged object, (2) describe_object of the tagged
         object, (3) tag->tag (the tag name, parenthesized in the source), (4)
         describe_object of the tag object itself ('in %s'). The translation
         reorders the four plain %s without positional specifiers, so the type
         lands in the location frame '%s で' and the tag-object description lands
         in the parentheses meant for the tag name — every slot is mislabeled.
         Keep the source argument order.
       - suggest-msgstr: "%s %s (%s) をタグ付けしています (タグオブジェクト : %s)"

    7. "unable to join lazy_name thread: %s"
       - Severity: P1
       - description: Mistranslation: 'join' here is pthread_join (waiting for
         the lazy_name worker thread to terminate, read-cache.c), not
         'participation'. 参加 means joining a group/activity and misleads the
         reader. Same error family as '%s thread failed to join: %s' (line 25102)
         already flagged with 終了待ち. Use 終了待ち (or keep 'join').
       - suggest-msgstr: "lazy_name スレッドの終了待ちができません : %s"

    8. "unable to join load_cache_entries thread: %s"
       - Severity: P1
       - description: Mistranslation: pthread_join of the load_cache_entries
         worker thread (read-cache.c), not 'participation'. Same 参加 error family
         as the flagged '%s thread failed to join' entry; 参加 misleads the reader
         about what failed. Use 終了待ち.
       - suggest-msgstr: "load_cache_entries スレッドの終了待ちができません : %s"

    9. "unable to join load_index_extensions thread: %s"
       - Severity: P1
       - description: Mistranslation: pthread_join of the load_index_extensions
         worker thread (read-cache.c), not 'participation'. Same 参加 error family
         as the flagged '%s thread failed to join' entry. Use 終了待ち.
       - suggest-msgstr: "load_index_extensions スレッドの終了待ちができません : %s"

    10. "%s unexpectedly said: '%s'"
        - Severity: P2
        - description: Unnatural phrasing: 予期せずに言いました reads as if the remote
          helper deliberately spoke in an unexpected manner. This warning
          (transport-helper.c) reports unexpected protocol output; 予期しない応答がありました
          is more natural and accurate.
        - suggest-msgstr: "%s から予期しない応答がありました : '%s'"

    11. "%s: already exists in working directory"
        - Severity: P2
        - description: Consistency: 'working directory' is rendered 作業ディレクトリ in
          13 lines file-wide vs only 2 lines of ワーキングディレクトリ. Unify on the
          dominant 作業ディレクトリ.
        - suggest-msgstr: "%s: 作業ディレクトリにすでに存在します"

    12. "%sCommitter: %.*s <%.*s>"
        - Severity: P2
        - description: Display alignment: in the English original
          Author:/Committer:/Date: values all start at column 11. The Japanese
          sibling entries 作成者 :    and 日付 :      put values at display column 12,
          but コミッター : puts them at 13 (one column off). Drop the space before the
          colon so the value column aligns with the sibling lines.
        - suggest-msgstr: "%sコミッター: %.*s <%.*s>"

    13. "'option' without a matching 'ok/error' directive"
        - Severity: P2
        - description: Nuance shift: 'without a matching ok/error directive'
          means no corresponding ok/error response exists, but が一致しない implies a
          response exists yet mismatches. Use 対応する...のない to express absence.
        - suggest-msgstr: "対応する 'ok/error' ディレクティブのない 'option'"

    14. "--author '%s' is not 'Name <email>' and matches no existing author"
        - Severity: P2
        - description: Cross-batch audit addition (missed by early batch):
          terminology consistency for 'author'. The file's dominant prose
          rendering is 作者 (16+ occurrences); 作成者 is the minority variant
          normalized throughout this review (10 sibling entries flagged, e.g.
          'override the author for the commit', 'the commit is authored by me
          now'). Line 5108. Use 作者.
        - suggest-msgstr: "--author '%s' は '名前 <メール>' 形式ではなく、既存の作者にも一致しません"

    15. "--rebase-merges with an empty string argument is deprecated and will
          stop working in a future version of Git. Use --rebase-merges without an
          argument instead, which does the same thing."
        - Severity: P2
        - description: Escape-sequence violation: the msgid is a single line with
          no \n, but the translation inserts a mid-string \n after 動作しなくなります。.
          Escape sequences must be preserved exactly as in msgid; remove the
          added \n.
        - suggest-msgstr: "空文字列引数付きの --rebase-merges は非推奨であり、将来の Git
          バージョンでは動作しなくなります。代わりに引数なしの --rebase-merges を使用してください。これは同じ動作をします。"

    16. "Advanced"
        - Severity: P2
        - description: Mistranslation: this is the 'Advanced' option-group
          heading in git fast-import (builtin/fast-import.c OPT_HIDDEN_GROUP),
          meaning advanced options. 詳細 means 'details', a different concept. Use
          上級.
        - suggest-msgstr: "上級"

    17. "Already up to date with $pretty_name"
        - Severity: P2
        - description: Unnatural grammar: '$pretty_name とすでに最新です' is not
          idiomatic Japanese (と directly before すでに最新). The octopus-merge message
          means the branch is already up to date with respect to $pretty_name;
          use に対して.
        - suggest-msgstr: "$pretty_name に対してすでに最新です"

    18. "BHFI changed '%ls'"
        - Severity: P2
        - description: Dangling argument: '%ls' (the worktree path) is appended
          without a particle. The fsmonitor health check (fsm-health-win32.c)
          reports that the BHFI of the worktree path changed; attach the path
          with の.
        - suggest-msgstr: "'%ls' の BHFI が変更されました"

    19. "Commit Body is:"
        - Severity: P2
        - description: Consistency: 'body' (of a commit message) is rendered 本文
          in 6 lines file-wide (e.g. コミットメッセージの本文が空) vs only this one line using
          ボディ. Unify on 本文.
        - suggest-msgstr: "コミット本文 :"

    20. "Declare which 8bit encoding to use [default: UTF-8]? "
        - Severity: P2
        - description: Unnatural grammar: 使用すると宣言しますか ('do you declare that you
          will use?') is not idiomatic for this send-email prompt asking the user
          to declare the encoding. Rephrase as a request.
        - suggest-msgstr: "使用する 8bit エンコーディングを宣言してください [デフォルト : UTF-8]? "

    21. "File '%s' exists but it could also be the range of commits\\nto produce
          patches for.  Please disambiguate by...\\n\\n    * Saying \\\"./%s\\\"
          if you mean a file; or\\n    * Giving --format-patch option if you mean
          a range.\\n"
        - Severity: P2
        - description: Readability: と言う ('say') is a literal rendering of the
          playful 'Saying' and reads oddly as an instruction, and it is
          inconsistent with 指定する in the parallel bullet. Use と指定する for both
          bullets.
        - suggest-msgstr: "ファイル '%s'
          は存在しますが、これはパッチを生成するためのコミット範囲でもある可能性があります。\\n以下のようにして曖昧さを解消してください
          :\\n\\n    * ファイルを意味する場合は \\\"./%s\\\" と指定する、または\\n    * 範囲を意味する場合は
          --format-patch オプションを指定する。\\n"

    22. "Finished dry-run migration of refs, the result can be found at '%s'\\n"
        - Severity: P2
        - description: Consistency: 'migration' is rendered 移行 in 11 lines
          file-wide vs only 3 lines of マイグレーション (all in the refs-migrate
          messages). Unify on the dominant 移行.
        - suggest-msgstr: "参照のドライラン移行が完了しました。結果は '%s' にあります\\n"

    23. "GPG sign commit"
        - Severity: P2
        - description: Omission: the object 'commit' is dropped. Sibling entries
          keep it (プッシュに GPG 署名する, 書き換えたコミットに GPG 署名する). Restore the object for
          clarity and consistency.
        - suggest-msgstr: "コミットに GPG 署名する"

    24. "GPG-sign commits"
        - Severity: P2
        - description: Omission: the object 'commits' is dropped, making this
          identical to the translation of 'GPG sign commit'. Sibling entries keep
          the object. Restore it.
        - suggest-msgstr: "コミットに GPG 署名する"

    25. "HEAD detached at "
        - Severity: P2
        - description: This string is a prefix: wt-status.c prints it and then
          appends the commit/branch name directly (status_printf_more with
          on_what, then branch_name). The Japanese word order places the particle
          'で' before the appended value, producing broken output like 'HEAD は
          でデタッチ abc1234'. Other prefix strings in this file use label style (e.g.
          'On branch ' -> 'ブランチ ', 'rebase in progress; onto ' -> 'リベースが進行中; 先
          '). Use a label-style prefix that reads correctly when the value is
          appended.
        - suggest-msgstr: "デタッチされた HEAD; 位置 "

    26. "HEAD detached from "
        - Severity: P2
        - description: Same prefix-concatenation problem as 'HEAD detached at ':
          the particle 'から' precedes the appended commit name, yielding
          ungrammatical output 'HEAD は からデタッチ abc1234'. Use a label-style prefix
          consistent with the rest of the file, distinguishing 'from' (origin)
          from 'at' (current position).
        - suggest-msgstr: "デタッチされた HEAD; 元 "

    27. "Malformed search regexp %s: %s"
        - Severity: P2
        - description: Cross-batch audit addition (missed by early batch):
          label-separator colon style. The file-wide dominant style is ' : '
          (~657 occurrences); this entry (line 620) keeps a bare ': ' between the
          two arguments. Same family as the flagged 'invalid ...: %s' entries.
          Suggest ' : '.
        - suggest-msgstr: "不正な検索正規表現 %s : %s"

    28. "No commits yet on "
        - Severity: P2
        - description: This is a prefix followed by the branch name (wt-status.c:
          color_fprintf with N_("No commits yet on ") then the branch). The
          translation drops the 'on <branch>' relation entirely, so the rendered
          output 'まだコミットはありません main' leaves the branch name dangling with no
          grammatical connection. Use a noun-phrase label so the appended branch
          name attaches naturally, matching the 'On branch ' -> 'ブランチ '
          convention.
        - suggest-msgstr: "まだコミットのないブランチ "

    29. "No remote-tracking branch for %s from %s"
        - Severity: P2
        - description: Dangling argument and mislabel: merge.c passes
          branch->merge[i]->src (the remote-side ref) as the first %s and
          branch->remote_name as the second. The first '%s' dangles after a
          complete sentence with no grammatical connection, and labeling the
          remote name as 'ソース' is misleading. Front the ref and name the remote
          explicitly, keeping placeholder order.
        - suggest-msgstr: "%s に対応するリモートトラッキングブランチがリモート %s にありません"

    30. "No such remote '%s'"
        - Severity: P2
        - description: Readability: the quoted argument dangles after a complete
          sentence. The sibling entry 'No such remote: '%s'' is translated
          'そのようなリモートはありません : '%s''; use the same separator.
        - suggest-msgstr: "そのようなリモートはありません : '%s'"

    31. "Not a valid commit name %s"
        - Severity: P2
        - description: Readability: the argument dangles after a complete
          sentence. The file's sibling entries with a colon in the msgid use ' :
          %s' (e.g. '有効なオブジェクト名ではありません : %s'); add the same separator for natural
          reading.
        - suggest-msgstr: "有効なコミット名ではありません : %s"

    32. "Not a valid object name %s"
        - Severity: P2
        - description: Readability: the argument dangles after a complete
          sentence; sibling entries use ' : %s' or ' : '%s'' as separator. Add
          the separator for consistency.
        - suggest-msgstr: "有効なオブジェクト名ではありません : %s"

    33. "Patch failed at %s %.*s"
        - Severity: P2
        - description: Readability: both arguments (message number and patch
          subject, per builtin/am.c) dangle after a complete sentence. Integrate
          them with the particle で before the verb.
        - suggest-msgstr: "パッチが %s %.*s で失敗しました"

    34. "Performing inexact rename detection"
        - Severity: P2
        - description: Wording: 非正確 is not standard Japanese (the standard
          negative form is 不正確, which would mean 'inaccurate' and misrepresent
          the meaning). 'Inexact rename detection' means similarity-based
          detection rather than exact-match detection. Use a phrasing that
          conveys 'not exact match'.
        - suggest-msgstr: "完全一致ではない名前変更検出を実行中"

    35. "Rebasing is not possible because you have unmerged files."
        - Severity: P2
        - description: Consistency: the rebase operation is rendered リベース
          throughout the file (e.g. 'Cannot rebase.' -> 'リベースできません。',
          'リベースはできません' pattern in 7+ entries). Leaving 'rebase' in English here
          is inconsistent. (The parallel 'pull はできません' entry is fine because the
          pull operation is consistently kept in English file-wide.)
        - suggest-msgstr: "未マージのファイルがあるため、リベースはできません。"

    36. "Salvage your data out of another SCM people love to hate"
        - Severity: P2
        - description: Wording: 愛憎 is a noun (love and hate) and 愛憎する is not a
          valid Japanese verb; it also loses the 'love to hate' humor (people
          enjoy hating it). Rephrase with a natural verb phrase.
        - suggest-msgstr: "人々が憎まずにはいられない別の SCM からデータを救出する"

    37. "Send this email reply required"
        - Severity: P2
        - description: Misinterpretation: in git-send-email.perl this is die
          __("Send this email reply required") unless defined $_, i.e. the user
          gave no answer to the 'Send this email?' prompt (EOF). 'reply required'
          means an answer to the prompt is required, not that sending an email
          reply is required. The current translation says 'sending a reply to
          this email is required', which is a different meaning.
        - suggest-msgstr: "このメールを送信するには応答が必要です"

    38. "The stash entry is kept in case you need it again."
        - Severity: P2
        - description: Nuance: 'in case you need it again' means the entry is
          kept unconditionally as a safeguard for possible future use.
          必要に応じて保持されます reads as 'kept as needed', suggesting the keeping itself
          is conditional. Minor semantic shift.
        - suggest-msgstr: "stash エントリは再度必要になった場合に備えて保持されています。"

    39. "Would set upstream of '%s' to '%s' of '%s'\\n"
        - Severity: P2
        - description: The third %s is the remote name ('of '%s''), but the
          translation appends it as a bare parenthesized value with no label,
          losing the 'which remote' relation. Add a リモート label inside the
          parentheses, keeping placeholder order.
        - suggest-msgstr: "'%s' の上流を '%s' に設定します (リモート '%s')\\n"

    40. "a notes merge into %s is already in-progress at %s"
        - Severity: P2
        - description: The second %s is the worktree path where the merge is in
          progress (builtin/notes.c passes wt->path). The bare parenthesized
          value gives no hint what it is; add a label.
        - suggest-msgstr: "%s へのノートマージがすでに進行中です (ワークツリー : %s)"

    41. "action when quoted CR is found"
        - Severity: P2
        - description: Mistranslation: 'quoted CR' in git-mailinfo means a CR
          that was quoted-printable encoded in the mail body (mailinfo.c sets
          have_quoted_cr when a decoded line ends with CRLF), not a CR 'with
          quotation marks'. 引用符付き (with quote marks) misrepresents the concept.
          The sibling entry 'quoted CRLF detected' has the same problem and
          should be fixed in the same direction.
        - suggest-msgstr: "quoted-printable でエンコードされた CR が見つかった場合のアクション"

    42. "add working tree state to the staged set of changes"
        - Severity: P2
        - description: Consistency: 'working tree' is rendered ワークツリー in 168
          lines file-wide; ワーキングツリー appears only here. Unify on the dominant
          ワークツリー.
        - suggest-msgstr: "ワークツリーの状態をステージ済みの変更セットに追加"

    43. "alias loop detected: expansion of '%s' does not terminate:%s"
        - Severity: P2
        - description: Typo: ループク should be ループ (loop). Note the trailing ':%s'
          without a space is correct because the argument starts with a newline
          (git.c builds "\n  %s" items); keep it unchanged.
        - suggest-msgstr: "エイリアスループが検出されました : '%s' の展開が終了しません :%s"

    44. "author"
        - Severity: P2
        - description: Consistency: this is the --author option placeholder
          (builtin/commit.c OPT_STRING). 'author' is rendered 作者 in 16 lines
          file-wide vs 作成者 in 11; unify on the dominant 作者 (the sibling
          description 'override author for commit' should follow the same
          direction).
        - suggest-msgstr: "作者"

    45. "bad boolean environment value '%s' for '%s'"
        - Severity: P2
        - description: Cosmetic: stray space after the opening parenthesis '(
          '%s')'; the sibling 'bad boolean config value' entry uses ('%s').
        - suggest-msgstr: "環境変数の不正な真偽値 '%s' ('%s')"

    46. "bad numeric config value '%s' for '%s' in %s: %s"
        - Severity: P2
        - description: Half-translated: the key argument dangles and 'in %s' is
          left in English. Follow the pattern of the 'bad config line %d in %s'
          family (Japanese source labels) and the boolean sibling ('%s'
          parenthesized key), keeping placeholder order value/key/source/error.
        - suggest-msgstr: "数値設定値 '%s' が不正です ('%s'、%s 内) : %s"

    47. "bad numeric config value '%s' for '%s' in blob %s: %s"
        - Severity: P2
        - description: Half-translated: 'in blob %s' left in English plus a stray
          space in '( '%s')'. Use the same Japanese source-label pattern as the
          'bad config line' family.
        - suggest-msgstr: "数値設定値 '%s' が不正です ('%s'、blob %s 内) : %s"

    48. "bad numeric config value '%s' for '%s' in command line %s: %s"
        - Severity: P2
        - description: Half-translated: 'in command line %s' left in English and
          the key argument dangles. The 'bad config line %d in command line %s'
          sibling uses コマンドライン %s.
        - suggest-msgstr: "数値設定値 '%s' が不正です ('%s'、コマンドライン %s 内) : %s"

    49. "bad numeric config value '%s' for '%s' in standard input: %s"
        - Severity: P2
        - description: Half-translated: 'in standard input' left in English and
          the key argument dangles. The 'bad config line %d in standard input'
          sibling uses 標準入力.
        - suggest-msgstr: "数値設定値 '%s' が不正です ('%s'、標準入力内) : %s"

    50. "bad numeric config value '%s' for '%s' in submodule-blob %s: %s"
        - Severity: P2
        - description: Half-translated: 'in submodule-blob %s' left in English
          and the key argument dangles. The 'bad config line %d in submodule-blob
          %s' sibling uses サブモジュール blob %s.
        - suggest-msgstr: "数値設定値 '%s' が不正です ('%s'、サブモジュール blob %s 内) : %s"

    51. "branch %s is missing commits."
        - Severity: P2
        - description: Semantic overshoot: in builtin/fast-import.c this fires
          when lookup_commit_reference_gently fails for the branch's old/new
          commit, i.e. the commit objects cannot be found. 'にはコミットがありません' states
          the branch has no commits at all (like an unborn branch), which is a
          different situation.
        - suggest-msgstr: "ブランチ %s のコミットが見つかりません。"

    52. "branch '%s' set up to track '%s'."
        - Severity: P2
        - description: Grammar: two を-marked objects in one clause (ブランチ '%s' を
          ... '%s' を追跡する). The branch is the subject of the embedded clause; use
          が for it, as natural Japanese requires.
        - suggest-msgstr: "ブランチ '%s' が '%s' を追跡するように設定しました。"

    53. "cannot abort from a branch yet to be born"
        - Severity: P2
        - description: Consistency: the abort operation is rendered 中止 in prose
          file-wide (25 lines, e.g. 'マージを中止するには "git merge --abort" を使用してください');
          this is the only prose entry keeping 'abort する' as a verb (other
          'abort' occurrences are the --abort option name, which stays English).
          Unify on 中止.
        - suggest-msgstr: "まだ生まれていないブランチでは中止することはできません"

    54. "cannot change to '%s'"
        - Severity: P2
        - description: Mistranslation: 'change to' here is chdir — setup.c
          repository discovery runs chdir(dir.buf) before this die (also git.c -C
          handling). 変更できません reads as 'cannot modify %s', but the failure is
          changing into a directory. Use 移動 (cf. 'cannot come back to cwd' →
          カレントディレクトリに戻れません).
        - suggest-msgstr: "'%s' に移動できません"

    55. "cannot mkdir %s"
        - Severity: P2
        - description: Precision: mkdir creates a directory; '%s を作成できません' loses
          the directory semantics and could read as a file-creation failure. The
          sibling 'cannot opendir '%s'' explicitly adds ディレクトリ. Make the object
          type clear.
        - suggest-msgstr: "ディレクトリ %s を作成できません"

    56. "cannot move a locked working tree, lock reason: %s\\nuse 'move -f -f' to
          override or unlock first"
        - Severity: P2
        - description: Mistranslation (nuance): 'override' here means overriding
          the worktree lock with -f -f, not overwriting content; 上書きするには ('to
          overwrite') misleads. Same pattern in all four locked-worktree
          move/remove messages. Use 強制実行するには.
        - suggest-msgstr: "ロックされたワークツリーは移動できません。ロック理由 : %s\\n強制実行するには 'move -f
          -f' を使用するか、最初にロック解除してください"

    57. "cannot move a locked working tree;\\nuse 'move -f -f' to override or
          unlock first"
        - Severity: P2
        - description: Mistranslation (nuance): same override→上書き issue as the
          lock-reason variant; 'override' means forcing past the lock, not
          overwriting. Use 強制実行するには.
        - suggest-msgstr: "ロックされたワークツリーは移動できません。\\n強制実行するには 'move -f -f'
          を使用するか、最初にロック解除してください"

    58. "cannot read trailers files"
        - Severity: P2
        - description: Consistency: 'trailer' is spelled トレーラ in 14 lines vs
          トレーラー in 4 (the trailer-file messages at po/ja.po lines
          23832/23835/23838/24940). Unify on the dominant トレーラ; the sibling
          entries should follow in their batches.
        - suggest-msgstr: "トレーラファイルを読み取れません"

    59. "cannot remove a locked working tree, lock reason: %s\\nuse 'remove -f
          -f' to override or unlock first"
        - Severity: P2
        - description: Mistranslation (nuance): same override→上書き issue;
          'override' means forcing past the worktree lock, not overwriting. Use
          強制実行するには.
        - suggest-msgstr: "ロックされたワークツリーは削除できません。ロック理由 : %s\\n強制実行するには 'remove -f
          -f' を使用するか、最初にロック解除してください"

    60. "cannot remove a locked working tree;\\nuse 'remove -f -f' to override or
          unlock first"
        - Severity: P2
        - description: Mistranslation (nuance): same override→上書き issue;
          'override' means forcing past the worktree lock, not overwriting. Use
          強制実行するには.
        - suggest-msgstr: "ロックされたワークツリーは削除できません。\\n強制実行するには 'remove -f -f'
          を使用するか、最初にロック解除してください"

    61. "cannot repack to clean up"
        - Severity: P2
        - description: Consistency: the repack operation is rendered 再パック in
          prose (7 lines, e.g. '最大のパック以外のすべてのパックを再パックする'; sibling 'cannot repack
          an incremental multi-pack-index' also uses 再パック). Only this entry keeps
          English 'repack できません' outside command syntax. Unify on 再パック.
        - suggest-msgstr: "クリーンアップのために再パックすることはできません"

    62. "cannot stream blob %s"
        - Severity: P2
        - description: Readability: ストリーム is used as a noun everywhere else in
          the file (ストリームオブジェクト, オブジェクトストリーム etc.); verbing it as 'ストリームできません' is
          awkward and unique. Use ストリーミングできません or ストリーム処理ができません.
        - suggest-msgstr: "blob %s をストリーミングできません"

    63. "cannot symlink '%s' '%s'"
        - Severity: P2
        - description: Argument labeling: setup.c copy_templates_1 calls
          symlink(lnk.buf, path->buf) — the first %s is the link target contents
          read from the template symlink, the second %s is the new link path.
          'シンボリックリンク '%s' から' mislabels the target string as an existing symlink.
          Label the first argument as the target.
        - suggest-msgstr: "ターゲット '%s' のシンボリックリンク '%s' を作成できません"

    64. "cannot unlink stray '%s'"
        - Severity: P2
        - description: Consistency: within the 'cannot unlink ...' family,
          'cannot unlink '%s'' and 'cannot unlink temporary alternates file' use
          削除できません while this entry keeps 'unlink できません'. (File-wide unlink
          renderings are split 3/3 with 'unable to unlink: %s' / 'could not
          unlink: %s' — report-level observation.) Align this family on 削除.
        - suggest-msgstr: "余分な '%s' を削除できません"

    65. "command expects a committish"
        - Severity: P2
        - description: Consistency: 'commit-ish' is rendered コミット-ish in 7
          translated lines (synopses [<コミット-ish>], 'オプション '%s' とコミット-ish
          は同時に使用できません', '%s は %s の有効なコミット-ish ではありません' etc.); only 2 prose
          entries keep English commit-ish (this one and 'revision argument '%s'
          is a %s, not a commit-ish'). Unify on the dominant コミット-ish.
        - suggest-msgstr: "コマンドにはコミット-ish が必要です"

    66. "convert <from> to <to> in anonymized output"
        - Severity: P2
        - description: Untranslated placeholders: word metavariables are
          translated file-wide (<object>→<オブジェクト>, <branch>→<ブランチ>,
          <rev>→<リビジョン>, <pattern>→<パターン>, and even multi-pack-index compact's
          <from> <to>→<開始> <終了>); this fast-export --anonymize-map description is
          the only entry leaving <from>/<to> in English. Translate them for
          consistency.
        - suggest-msgstr: "匿名化出力で <変換元> を <変換先> に変換する"

    67. "could not dup helper output fd"
        - Severity: P2
        - description: Tense: 'could not' reports a past failure and is rendered
          できませんでした throughout this message family; this entry uses present-tense
          できません (which fits the sibling "can't dup helper output fd" but not
          'could not'). Use the past form.
        - suggest-msgstr: "ヘルパー出力 fd を dup できませんでした"

    68. "could not find author in commit %s"
        - Severity: P2
        - description: Consistency: 'author' is rendered 作者 in 16 lines file-wide
          (including 'corrupt author: missing date information' → 壊れた作者 and
          'could not parse author script' → 作者スクリプト in this same batch) vs 作成者 in
          a minority of prose entries. Unify on the dominant 作者; also match the
          past-tense 見つかりませんでした used by sibling 'could not find' messages.
        - suggest-msgstr: "コミット %s に作者が見つかりませんでした"

    69. "could not mark as interactive"
        - Severity: P2
        - description: Consistency: 'interactive' is rendered 対話的 in 14 lines
          file-wide (対話的なリベース etc.); 対話式 appears only here. Unify on the dominant
          対話的.
        - suggest-msgstr: "対話的としてマークできませんでした"

    70. "could not remove temporary migration directory '%s'"
        - Severity: P2
        - description: Consistency: 'migration' is rendered 移行 in 11 lines (e.g.
          'could not migrate git directory' → 移行できませんでした, 'for migration to work'
          → 移行を機能させるには in this batch) vs マイグレーション in 3 refs-migration entries.
          Unify on the dominant 移行 (the sibling 'migrated refs can be found at
          '%s'' should follow).
        - suggest-msgstr: "一時移行ディレクトリ '%s' を削除できませんでした"

    71. "could not setenv '%s'"
        - Severity: P2
        - description: Grammar/consistency: syscall-failure messages use the 'X
          ができません/できませんでした' pattern ('%s の stat ができませんでした', 'chmod %cx '%s'
          ができません'); here the object is wedged between setenv and できませんでした without
          a particle. Add が for the established pattern.
        - suggest-msgstr: "setenv '%s' ができませんでした"

    72. "cover-from-description-mode"
        - Severity: P2
        - description: Readability: this is the OPT_STRING argument placeholder
          for --cover-from-description (builtin/log.c), shown in the usage
          synopsis. Sibling placeholders are concise nouns (reroll-count→リロール回数,
          dir→ディレクトリ, prefix→プレフィックス); this long descriptive phrase makes the
          synopsis line verbose. Use a concise placeholder.
        - suggest-msgstr: "カバーレターモード"

    73. "delete merged branches whose upstream matches <pattern> (repeatable)"
        - Severity: P2
        - description: Consistency: 'upstream' is rendered 上流 in 32 translated
          lines file-wide (上流ブランチ, 上流情報, 上流トラッキング etc.); アップストリーム appears in only
          3 entries (this one, 'print only branches whose upstream matches
          <branch>' and 'label for the upstream side in conflict markers'). Unify
          on the dominant 上流.
        - suggest-msgstr: "上流が <パターン> に一致するマージ済みブランチを削除する (複数指定可)"

    74. "did you mean `--%s` (with two dashes)?"
        - Severity: P2
        - description: Cross-batch audit addition (missed by early batch):
          numeral-counter spacing. The file's dominant style puts a space between
          numeral and counter ('2 つ', 13 occurrences vs '2つ' outliers being
          normalized). Line 21124: ダッシュ2つ should be ダッシュ 2つ. The backtick quotes
          here match the msgid and are correct.
        - suggest-msgstr: "もしかして `--%s` (ダッシュ 2つ) ですか？"

    75. "do not hide commits by grafts"
        - Severity: P2
        - description: Consistency: 'graft' is rendered 移植 in 4 entries ('%s'
          への移植は不要です, 以下の移植を変換できませんでした, 既存の移植ファイルを変換する, 参照リポジトリ '%s' は移植されています);
          this is the only entry keeping English 'grafts'. Unify on 移植.
        - suggest-msgstr: "移植によるコミットの隠蔽を行わない"

    76. "during repack, collect pack-files of smaller size into a batch that is
          larger than this size"
        - Severity: P2
        - description: Consistency: the repack operation is rendered 再パック in
          prose file-wide (7+ entries, e.g. 'do not repack this pack' →
          このパックを再パックしない in this batch); this option description keeps English
          'repack 中に'. Unify on 再パック (command syntax 'git multi-pack-index
          repack' stays English).
        - suggest-msgstr: "再パック中に、このサイズより大きいバッチに、より小さいサイズのパックファイルを収集する"

    77. "empty mbox: '%s'"
        - Severity: P2
        - description: Cosmetic consistency: the file-wide colon style is ' : '
          with spaces (sibling 'empty file name: '%s'' → 空のファイル名 : '%s'); this
          entry uses 'mbox: '%s'' without spaces. Align with the established
          style.
        - suggest-msgstr: "空の mbox : '%s'"

    78. "entry '%s' in tree %s has blob mode, but is not a blob"
        - Severity: P2
        - description: Subject misassignment: same pattern as the tree-mode
          sibling — the entry has blob mode but is not a blob; the translation
          wrongly attributes this to the tree. Keep the entry as the subject.
        - suggest-msgstr: "ツリー %s 内のエントリ '%s' は blob モードですが、blob ではありません"

    79. "entry '%s' in tree %s has tree mode, but is not a tree"
        - Severity: P2
        - description: Subject misassignment: it is the ENTRY (inside tree %s)
          that has tree mode but is not a tree; the translation makes the tree
          itself the subject ('ツリー %s はツリーモードですが、ツリーではありません'), which states a
          different and confusing fact. Keep the entry as the subject.
        - suggest-msgstr: "ツリー %s 内のエントリ '%s' はツリーモードですが、ツリーではありません"

    80. "expected '%.*s' in submodule path '%s' not to be a symbolic link"
        - Severity: P2
        - description: Broken quoting: the opening single quote before %.*s is
          dropped (msgid has '%.*s'; msgstr starts with %.*s' leaving an
          unmatched closing quote). Verified at po/ja.po line 24712. The sibling
          'expected submodule path '%s' not to be a symbolic link' quotes
          correctly.
        - suggest-msgstr: "'%.*s' (サブモジュールパス '%s' 内) はシンボリックリンクではないことが期待されます"

    81. "expected no other sections to be sent after no '%s'"
        - Severity: P2
        - description: Mistranslation: fetch-pack.c passes the protocol keyword
          'ready' — the message refers to the literal 'no ready' protocol line,
          after which no other sections may be sent (TRANSLATORS comment
          confirms). The translation reads 'when there is no %s', turning the
          protocol line into a statement about absence. Keep 'no %s' as the
          protocol line.
        - suggest-msgstr: "'no %s' の後に他のセクションが送信されないことを期待しました"

    82. "expected something after combine:"
        - Severity: P2
        - description: Cosmetic: the trailing ' :' is redundant — the colon in
          the msgid belongs to the fast-import command name 'combine:', which is
          already preserved at the start. The sentence should end after 必要です.
        - suggest-msgstr: "combine: の後に何かが必要です"

    83. "external filter '%s' failed %d"
        - Severity: P2
        - description: Dangling argument: convert.c passes the filter's exit
          status as %d; the bare trailing number is unlabeled (file convention
          labels such values, e.g. 'exit code: %d' → 終了コード : %d, and uses ' : '
          separators). Label the status.
        - suggest-msgstr: "外部フィルタ '%s' が失敗しました (終了コード : %d)"

    84. "failed writing reworded commit"
        - Severity: P2
        - description: Terminology consistency: the 'reword' operation is
          rendered as 言い換え in prose elsewhere in this file (e.g. the reword todo
          descriptions around lines 5119-5130 use 言い換え), while sibling operations
          fixup/squash are deliberately kept in English. Keeping 'reword' in
          English here breaks the established reword→言い換え convention. Suggest
          aligning with the dominant rendering.
        - suggest-msgstr: "言い換えたコミットの書き込みに失敗しました"

    85. "fetching ref %s failed: %s"
        - Severity: P2
        - description: Terminology consistency: the fetch operation is
          overwhelmingly rendered as 取得 in prose throughout this file (140+
          occurrences, including the adjacent entry 'fetch failed.' →
          '取得に失敗しました。'). This entry is the sole 'fetch に失敗' outlier; English
          'fetch' is otherwise reserved for command syntax. Suggest using 取得 for
          consistency.
        - suggest-msgstr: "参照 %s の取得に失敗しました : %s"

    86. "git last-modified [--recursive] [--show-trees] [--max-depth=<depth>]
          [-z]\\n                  [<revision-range>] [[--] <pathspec>...]"
        - Severity: P2
        - description: Terminology consistency: the <pathspec> placeholder is
          rendered as <パススペック> throughout this file (37 occurrences, including
          the synopses of git add, git status, git reset, git diff --no-index,
          git clean, git commit). This entry is the only synopsis translating
          <pathspec> as <パス>, which also loses the pattern-matching meaning of a
          pathspec. Suggest aligning with the dominant rendering.
        - suggest-msgstr: "git last-modified [--recursive] [--show-trees]
          [--max-depth=<深さ>] [-z]\\n                  [<リビジョン範囲>] [[--]
          <パススペック>...]"

    87. "git mailinfo [<options>] <msg> <patch> < mail >info"
        - Severity: P2
        - description: Untranslated placeholders: <msg> is rendered as <メッセージ> in
          every other synopsis in this file (git commit -m <msg>, git notes
          add/append -m <msg>, git tag -m <msg>); this is the sole English
          leftover. <patch> can likewise be <パッチ> (パッチ is the established
          rendering elsewhere). The literal shell redirection '< mail >info' must
          stay unchanged.
        - suggest-msgstr: "git mailinfo [<オプション>] <メッセージ> <パッチ> < mail >info"

    88. "git remote add [<options>] <name> <url>"
        - Severity: P2
        - description: Placeholder consistency: the <url> placeholder is kept as
          lowercase <url> in the dominant rendering across this file (8
          occurrences, including the sibling synopsis 'git remote add [-t
          <branch>] ... <name> <url>' of the very same command, git submodule add
          usage, and git url-parse). Only 3 entries use <URL>. The two git remote
          add synopsis variants should render the placeholder identically.
          Suggest <url>.
        - suggest-msgstr: "git remote add [<オプション>] <名前> <url>"

    89. "git remote set-url --delete <name> <url>"
        - Severity: P2
        - description: Placeholder consistency: the <url> placeholder is kept as
          lowercase <url> in the dominant rendering across this file (8
          occurrences, e.g. git remote add -t synopsis, git submodule add usage,
          git url-parse); only 3 entries use <URL>, including the sibling 'git
          remote add [<options>]' already flagged. Suggest <url>.
        - suggest-msgstr: "git remote set-url --delete <名前> <url>"

    90. "git repack [-a] [-A] [-d] [-f] [-F] [-l] [-n] [-q] [-b]
          [-m]\\n[--window=<n>] [--depth=<n>] [--threads=<n>]
          [--keep-pack=<pack-name>]\\n[--write-midx[=<mode>]]
          [--name-hash-version=<n>] [--path-walk]\\n[--filter=<filter-spec>]
          [--drop-filtered [--dry-run]]"
        - Severity: P2
        - description: Terminology consistency: <filter-spec> / 'filter spec' is
          rendered as フィルタ仕様 in the other 5 occurrences in this file (git
          pack-objects synopsis, git submodule update synopsis, 'invalid
          filter-spec', 'sub-filter-spec', 'combine filter specs'). This is the
          sole フィルタ指定 variant. Suggest フィルタ仕様.
        - suggest-msgstr: "git repack [-a] [-A] [-d] [-f] [-F] [-l] [-n] [-q]
          [-b] [-m]\\n[--window=<n>] [--depth=<n>] [--threads=<n>]
          [--keep-pack=<パック名>]\\n[--write-midx[=<モード>]] [--name-hash-version=<n>]
          [--path-walk]\\n[--filter=<フィルタ仕様>] [--drop-filtered [--dry-run]]"

    91. "git replace [-f] <object> <replacement>"
        - Severity: P2
        - description: Reversed meaning: <replacement> is the NEW object that
          replaces <object>. This file's own type-mismatch message establishes
          置換対象オブジェクト = 'replaced object' and 置換オブジェクト = 'replacement object'
          (po/ja.po lines 13188-13189, builtin/replace.c:190). Rendering
          <replacement> as <置換対象> therefore points to the wrong side — the object
          being replaced, which is <object> itself. Use 置換オブジェクト.
        - suggest-msgstr: "git replace [-f] <オブジェクト> <置換オブジェクト>"

    92. "giving up"
        - Severity: P2
        - description: Minor naturalness: 'giving up' is a terminal status
          message emitted at the moment the operation is abandoned; the
          progressive 諦めています ('am in the process of giving up') reads oddly in
          Japanese for an instantaneous decision. The plain 諦めます matches the tone
          of other terminal status messages in this file.
        - suggest-msgstr: "諦めます"

    93. "group by committer rather than author"
        - Severity: P2
        - description: Terminology consistency: 'author' is rendered as 作者 in the
          dominant prose usage across this file (16 occurrences vs 作成者 11); the
          作成者 variants are being aligned to 作者 (display-header alignment entries
          excluded). This shortlog option should follow the dominant rendering.
        - suggest-msgstr: "作者ではなくコミッターでグループ化する"

    94. "if the commit-graph is split, only verify the tip file"
        - Severity: P2
        - description: Misleading rendering: 'tip' is consistently 先端 elsewhere
          in this file (12+ occurrences: 先端コミット, 旧先端/新先端, ブランチの先端). The
          commit-graph chain's tip file is the newest graph at the tip of the
          chain; 先頭ファイル ('first/head file') suggests the opposite end (the base
          file). Suggest 先端ファイル.
        - suggest-msgstr: "commit-graph が分割されている場合、先端ファイルのみを検証する"

    95. "ignore author date and use current date"
        - Severity: P2
        - description: Terminology consistency: 'author' → 作者 is the dominant
          prose rendering in this file (16 vs 作成者 11); align this 'author date'
          option with 作者日付 (the sibling 'make committer date match author date'
          entry needs the same alignment).
        - suggest-msgstr: "作者日付を無視して現在の日付を使用する"

    96. "ignoring dangling symref %s"
        - Severity: P2
        - description: Terminology consistency: 'symref' is rendered as シンボリック参照
          in the 10 prose occurrences across this file (e.g. 'dangling symref
          already exists' → 宙ぶらりんなシンボリック参照, 'symbolic ref' option descriptions).
          This is the sole prose entry keeping English 'symref' (the other
          English occurrence is the literal protocol keyword 'symref-target',
          which must stay). Suggest シンボリック参照.
        - suggest-msgstr: "宙ぶらりんなシンボリック参照 %s を無視します"

    97. "invalid %s: %s"
        - Severity: P2
        - description: Colon style consistency: this file overwhelmingly uses the
          spaced colon ' : ' as separator (657 occurrences); only a handful of
          entries use a bare ': ' (this entry, 'invalid new/old/object ID',
          'invalid key (newline)', 'invalid line %d'). Suggest aligning with the
          file-wide ' : ' style.
        - suggest-msgstr: "無効な %s : %s"

    98. "invalid key (newline): %s"
        - Severity: P2
        - description: Colon style consistency: file-wide separator style is ' :
          ' (657 occurrences vs a handful of bare ': ' outliers). Suggest
          aligning.
        - suggest-msgstr: "無効なキー (改行あり) : %s"

    99. "invalid line %d: %.*s"
        - Severity: P2
        - description: Colon style consistency: file-wide separator style is ' :
          ' (657 occurrences vs a handful of bare ': ' outliers). Suggest
          aligning.
        - suggest-msgstr: "無効な行 %d : %.*s"

    100. "invalid new object ID: '%s'"
         - Severity: P2
         - description: Colon style consistency: file-wide separator style is ' :
           ' (657 occurrences vs a handful of bare ': ' outliers). Suggest
           aligning (the sibling 'invalid old object ID' / 'invalid object ID'
           entries need the same fix).
         - suggest-msgstr: "無効な新オブジェクト ID : '%s'"

    101. "invalid number of threads specified (%d) for %s"
         - Severity: P2
         - description: Dangling argument: builtin/grep.c:309 passes the
           configuration variable name (grep.threads) as %s — the msgid says the
           thread count is invalid FOR that config variable. The translation
           drops the 'for' relation and appends an unlabeled (%s), leaving the
           reader unable to tell what (%s) refers to. Restore the relation.
         - suggest-msgstr: "%s に指定されたスレッド数 (%d) が無効です"

    102. "invalid object ID: '%s'"
         - Severity: P2
         - description: Colon style consistency: file-wide label separator style
           is ' : ' (657 occurrences); the 'invalid ...' family of messages
           mostly uses it, with only a handful of bare ': ' outliers (this entry
           and its old/new siblings). Suggest aligning.
         - suggest-msgstr: "無効なオブジェクト ID : '%s'"

    103. "invalid old object ID: '%s'"
         - Severity: P2
         - description: Colon style consistency: file-wide label separator style
           is ' : ' (657 occurrences); align this bare ': ' outlier with the
           sibling 'invalid new object ID' fix.
         - suggest-msgstr: "無効な旧オブジェクト ID : '%s'"

    104. "invalid onto: '%s'"
         - Severity: P2
         - description: Colon style consistency: file-wide label separator style
           is ' : ' (657 occurrences); this 'invalid ...' entry uses a bare ': '.
           Suggest aligning.
         - suggest-msgstr: "無効な onto : '%s'"

    105. "invalid orig-head: '%s'"
         - Severity: P2
         - description: Colon style consistency: file-wide label separator style
           is ' : ' (657 occurrences); this 'invalid ...' entry uses a bare ': '.
           Suggest aligning.
         - suggest-msgstr: "無効な orig-head : '%s'"

    106. "invalid trailer '%s': missing key before separator"
         - Severity: P2
         - description: Two consistency fixes: (1) 'trailer' is rendered as トレーラ
           in the dominant usage (14 vs トレーラー 4, being aligned); (2) the
           separator colon should use the file-wide spaced ' : ' style (657
           occurrences) instead of a bare ': '.
         - suggest-msgstr: "無効なトレーラ '%s' : 区切り文字の前にキーがありません"

    107. "label for the upstream side in conflict markers"
         - Severity: P2
         - description: Terminology consistency: 'upstream' is rendered as 上流 in
           the dominant usage across this file (32 occurrences vs アップストリーム only
           3, all being aligned to 上流). This conflict-marker label option should
           follow the dominant rendering.
         - suggest-msgstr: "競合マーカーの上流側のラベル"

    108. "ls-tree returned unexpected return code %d"
         - Severity: P2
         - description: Terminology consistency: process return/exit codes are
           rendered as 終了コード throughout this file (7+ occurrences, e.g. 'bad exit
           code %d', 'command died with exit code %d'); this is the sole リターンコード
           variant. Suggest 終了コード.
         - suggest-msgstr: "ls-tree が予期しない終了コード %d を返しました"

    109. "make committer date match author date"
         - Severity: P2
         - description: Terminology consistency: 'author' → 作者 is the dominant
           prose rendering in this file (16 vs 作成者 11); align this 'author date'
           option with 作者日付, matching the sibling 'ignore author date and use
           current date' fix.
         - suggest-msgstr: "コミッター日付を作者日付に一致させる"

    110. "migrated refs can be found at '%s'"
         - Severity: P2
         - description: Terminology consistency: 'migration/migrate' is rendered
           as 移行 in the dominant usage across this file (11 vs マイグレーション 3, being
           aligned; e.g. the sibling 'Finished dry-run migration of refs' and
           'could not remove temporary migration directory' fixes, and 'migrate
           the reference database' → 移行する in this same command family). Suggest
           移行された.
         - suggest-msgstr: "移行された参照は '%s' にあります"

    111. "more than two blobs given: '%s'"
         - Severity: P2
         - description: Off-by-one mistranslation: 'more than two' means >2
           (three or more). builtin/diff.c:601 dies when a THIRD blob is given
           (if (2 <= blobs)). 2 つ以上 means 'two or more' (>=2), which would
           wrongly suggest two blobs are already an error — but two blobs are the
           normal supported case. Use 2 つを超える (or 3 つ以上).
         - suggest-msgstr: "2 つを超える blob が指定されました : '%s'"

    112. "name:filename"
         - Severity: P2
         - description: Literal syntax misrepresented: this is the argument
           placeholder for git fast-import --rewrite-submodules-from/to; the
           argument is parsed by strchr(arg, ':') (builtin/fast-import.c:3798)
           and must be typed as name:filename with NO space around the colon.
           Translating the placeholder words is fine (the sibling help entries
           use <名前>/<ファイル名>), but the inserted space before the colon ('名前
           :ファイル名') misrepresents the literal syntax — the file-wide label-colon
           ' : ' convention must not apply to syntax tokens. Remove the space.
         - suggest-msgstr: "名前:ファイル名"

    113. "new mode (%o) of %s does not match old mode (%o) of %s"
         - Severity: P2
         - description: Stray space: there is an extra space between が and 古いモード
           (verified at po/ja.po line 1122; the sibling single-%s entry at line
           1118 has no space). Japanese text does not use inter-word spaces here.
           Remove it.
         - suggest-msgstr: "新しいモード (%o) (%s の) が古いモード (%o) (%s の) と一致しません"

    114. "not a %s (actually a %s): %s"
         - Severity: P2
         - description: Label-separator colon style inconsistency. The file-wide
           dominant style for label separators is ' : ' (spaced colon, ~657
           occurrences, e.g. 'not a commit: %s' -> 'コミットではありません : %s', 'not a
           valid object: %s' -> '有効なオブジェクトではありません : %s'). This entry uses a bare
           ': ' after the closing parenthesis, which is an outlier. Suggest
           aligning with the dominant ' : ' style.
         - suggest-msgstr: "%s ではありません (実際は %s) : %s"

    115. "not a blob (actually a %s): %s"
         - Severity: P2
         - description: Label-separator colon style inconsistency, same family as
           'not a %s (actually a %s): %s'. File-wide dominant style is ' : '
           (spaced colon, ~657 occurrences); sibling entries such as 'not a tree
           object: %s' use 'ツリーオブジェクトではありません : %s'. The bare ': ' here is an
           outlier. Suggest ' : '.
         - suggest-msgstr: "blob ではありません (実際は %s) : %s"

    116. "not a commit (actually a %s): %s"
         - Severity: P2
         - description: Label-separator colon style inconsistency, same family as
           the two 'actually a %s' entries above. File-wide dominant style is ' :
           ' (~657 occurrences); the direct sibling 'not a commit: %s' is
           translated 'コミットではありません : %s'. The bare ': ' here is an outlier.
           Suggest ' : '.
         - suggest-msgstr: "コミットではありません (実際は %s) : %s"

    117. "not a git repository (or any of the parent directories): %s"
         - Severity: P2
         - description: Label-separator colon style inconsistency. File-wide
           dominant style is ' : ' (~657 occurrences); the close sibling 'not a
           git repository: '%s'' is translated 'git リポジトリではありません : '%s''. The
           bare ': ' after the closing parenthesis here is an outlier. Suggest '
           : '.
         - suggest-msgstr: "git リポジトリではありません (または親ディレクトリのいずれでもありません) : %s"

    118. "option `%s' expects \\\"%s\\\" or \\\"%s\\\""
         - Severity: P2
         - description: Quote character changed: the msgid uses the GNU-style
           `%s' quote pair, and the file overwhelmingly preserves it verbatim in
           translations (~967 lines keep %s'). This entry replaces the closing
           apostrophe with a backtick (`%s`), one of only 3 such deviations (the
           other msgstr lines with %s` have msgids that already use backticks).
           Suggest keeping `%s' as in the source.
         - suggest-msgstr: "オプション `%s' は \\\"%s\\\" または \\\"%s\\\" を期待します"

    119. "option `%s' expects \\\"always\\\", \\\"auto\\\", or \\\"never\\\""
         - Severity: P2
         - description: Quote character changed, same family as 'option `%s'
           expects \"%s\" or \"%s\"': msgid uses `%s' but msgstr uses `%s`.
           File-wide convention preserves `%s' (~967 lines). Suggest keeping `%s'.
         - suggest-msgstr: "オプション `%s' は \\\"always\\\"、\\\"auto\\\"、または
           \\\"never\\\" を期待します"

    120. "option `%s' must point to a commit"
         - Severity: P2
         - description: Quote character changed, same family as the two 'option
           `%s' expects' entries: msgid uses `%s' but msgstr uses `%s`. File-wide
           convention preserves `%s' (~967 lines); sibling entries in the same
           command keep `%s' (e.g. 'option `%s' requires a value'). Suggest
           keeping `%s'.
         - suggest-msgstr: "オプション `%s' はコミットを指している必要があります"

    121. "output in stuck long form"
         - Severity: P2
         - description: Readability: 'スティック形式の長い形式' stacks 形式 twice ('long form
           of stuck form'), which is clunky. 'stuck long form' is parse-options
           jargon for the --option=value concatenated layout. Suggest
           parenthesizing to avoid the doubled noun.
         - suggest-msgstr: "スティック形式 (長い形式) で出力する"

    122. "override author for commit"
         - Severity: P2
         - description: Terminology consistency: 'author' is rendered 作者 in the
           dominant prose usage across this file (16 vs 作成者 outliers being
           aligned; e.g. sibling fixes for 'author' placeholder, 'no author
           found', 'ignore author date', 'group by committer'). This option help
           (line 5229) uses 作成者. Suggest 作者. (override→上書き is fine here; the 強制実行
           convention applies only to worktree-lock override.)
         - suggest-msgstr: "コミットの作者を上書きする"

    123. "path '%s': cannot merge"
         - Severity: P2
         - description: Label-separator colon style inconsistency. The file-wide
           dominant style for label separators is ' : ' (spaced colon, ~657
           occurrences). This entry uses a bare ': ' after the quoted path, which
           is an outlier. Suggest ' : '.
         - suggest-msgstr: "パス '%s' : マージできません"

    124. "path too long (%d char, SHA1: %s): %s"
         - Severity: P2
         - description: Label-separator colon style inconsistency: the outer
           separator before the final %s uses bare ': ' while the file-wide
           dominant style is ' : ' (~657 occurrences). The inner 'SHA1: %s' may
           stay as-is (sibling 'unsupported file mode: 0%o (SHA1: %s)' keeps the
           inner colon unchanged at line 1364). Fix only the outer separator.
         - suggest-msgstr: "パスが長すぎます (%d 文字, SHA1: %s) : %s"

    125. "path:content"
         - Severity: P2
         - description: Literal syntax misrepresented: this is the argument
           placeholder for git archive --add-virtual-file (archive.c:666 .argh);
           the argument is split at the colon via strchr(p, ':') (archive.c:595)
           and must be typed as path:content with NO space around the colon.
           Translating the placeholder words is fine, but the inserted spaces
           ('パス : 内容') misrepresent the literal syntax — the file-wide
           label-colon ' : ' convention must not apply to syntax tokens (same
           family as name:filename). Remove the spaces.
         - suggest-msgstr: "パス:内容"

    126. "please use two different terms"
         - Severity: P2
         - description: Number-spacing consistency: the file dominant style puts
           a space between the numeral and the counter ('2 つ', 13 occurrences vs
           '2つ' 2). This entry (line 2507) uses '2つ'. Suggest '2 つ'.
         - suggest-msgstr: "2 つの異なる用語を使用してください"

    127. "print only branches whose upstream matches <branch> (repeatable)"
         - Severity: P2
         - description: Terminology consistency: 'upstream' is rendered 上流 in the
           dominant usage across this file (32 vs アップストリーム 3, all being aligned;
           e.g. 'no upstream configured for branch' → 上流, and the sibling 'delete
           merged branches whose upstream matches <pattern>' fix). This entry
           (line 3205) is the last アップストリーム outlier. Suggest 上流.
         - suggest-msgstr: "上流が <ブランチ> に一致するブランチのみを表示する (複数指定可)"

    128. "quoted CRLF detected"
         - Severity: P2
         - description: Mistranslation: 'quoted' here refers to quoted-printable
           encoding (RFC 2045), not quotation marks — the message fires when a
           CRLF appears encoded as =0D=0A in mail patches. 引用符付き ('with quotation
           marks') misreads the technical term. The sibling 'action when quoted
           CR is found' was already aligned to quoted-printable エンコード. Suggest
           quoted-printable でエンコードされた.
         - suggest-msgstr: "quoted-printable でエンコードされた CRLF が検出されました"

    129. "read .gitattributes in working directory"
         - Severity: P2
         - description: Terminology consistency: 'working directory' is rendered
           作業ディレクトリ in the dominant usage across this file (13 vs ワーキングディレクトリ 2;
           the sibling '%s: already exists in working directory' was already
           aligned). This option help (line 1479) is the last ワーキングディレクトリ
           outlier. Suggest 作業ディレクトリ.
         - suggest-msgstr: "作業ディレクトリの .gitattributes を読み取る"

    130. "recurse into nested submodules"
         - Severity: P2
         - description: Grammar/consistency: 'を再帰する' uses 再帰する transitively with
           を, which is non-standard; the direct siblings 'recurse through
           submodules' (line 3220) and 'recurse into subtrees' (line 9070) both
           use を再帰的に処理する. Suggest aligning.
         - suggest-msgstr: "ネストされたサブモジュールを再帰的に処理する"

    131. "reformat multiline trailer values as single-line values"
         - Severity: P2
         - description: Number-spacing consistency: the file puts spaces around
           numerals in Japanese text (' 1 行' spaced elsewhere; '2 つ' dominant
           over '2つ'). 'を1行' at line 9034 is the sole unspaced instance. Suggest
           'を 1 行'.
         - suggest-msgstr: "複数行のトレーラ値を 1 行の値として再フォーマットする"

    132. "refusing to %s notes in %s (outside of refs/notes/)"
         - Severity: P2
         - description: Dangling argument: the second %s (the notes ref location,
           'in %s' in the source) is appended after the verb with no particle or
           separator, leaving it unattached. Sibling 'refusing to' messages
           integrate their arguments; the established fix pattern for dangling
           trailing args in this file is a ' : ' separator. Suggest adding it
           (keeping placeholder order).
         - suggest-msgstr: "ノートの %s を拒否します : %s (refs/notes/ の外側)"

    133. "refusing to force and skip creation of reflog"
         - Severity: P2
         - description: Clarity: this error fires when the contradictory flags
           REF_FORCE_CREATE_REFLOG and REF_SKIP_CREATE_REFLOG are set
           simultaneously (refs.c:1478-1481). The current wording '作成を強制してスキップする'
           reads as a sequential action (force creation, then skip), obscuring
           that the two requests conflict. Suggest making the simultaneity
           explicit.
         - suggest-msgstr: "reflog 作成の強制とスキップの同時指定を拒否します"

    134. "remote-curl: usage: git remote-curl <remote> [<url>]"
         - Severity: P2
         - description: Placeholder consistency: lowercase English <url> is the
           dominant form in synopses (8 vs <URL> 3, being aligned; e.g. 'git
           remote add' and 'git remote set-url --delete' fixes). This usage line
           (22588) uses [<URL>]. Suggest [<url>]. (The protocol literal '<url>
           <path>' elsewhere stays as-is, correct.)
         - suggest-msgstr: "remote-curl: 使い方 : git remote-curl <リモート> [<url>]"

    135. "replacing invalid signature for commit '%.*s'\\n  allegedly by %s"
         - Severity: P2
         - description: Label-separator colon style inconsistency: '署名者 (自称): %s'
           uses bare ': ' while the file-wide dominant style is ' : ' (~657
           occurrences; same family as the 'actually a %s' entries fixed
           earlier). The rendering of 'allegedly by' as 署名者 (自称) is good; only
           the colon spacing needs aligning.
         - suggest-msgstr: "コミット '%.*s' の無効な署名を置き換えています\\n  署名者 (自称) : %s"

    136. "replacing invalid signature for commit '%.100s...'\\n  allegedly by %s"
         - Severity: P2
         - description: Label-separator colon style inconsistency, same family as
           the '%.*s' variant: bare ': ' after 署名者 (自称) vs file-wide ' : ' (~657
           occurrences). Suggest ' : '.
         - suggest-msgstr: "コミット '%.100s...' の無効な署名を置き換えています\\n  署名者 (自称) : %s"

    137. "replacing invalid signature for commit\\n  allegedly by %s"
         - Severity: P2
         - description: Label-separator colon style inconsistency, same family as
           the two quoted-commit variants: bare ': ' after 署名者 (自称) vs file-wide
           ' : ' (~657 occurrences). Suggest ' : '.
         - suggest-msgstr: "コミットの無効な署名を置き換えています\\n  署名者 (自称) : %s"

    138. "repo URL: '%s' must be absolute or begin with ./|../"
         - Severity: P2
         - description: Label-separator colon style inconsistency. The file-wide
           dominant style for label separators is ' : ' (spaced colon, ~657
           occurrences). This entry (line 15197) uses a bare ': ' after the URL
           label. Suggest ' : '.
         - suggest-msgstr: "リポジトリ URL : '%s' は絶対パス、または ./|../ で始まる必要があります"

    139. "repository lacks the necessary blob to perform 3-way merge."
         - Severity: P2
         - description: Number-spacing consistency: the sibling entries use a
           space before 3方マージ ('リポジトリに 3方マージにフォールバックする...' line 2153, '場合に
           3方マージを行う' line 11748). 'に3方マージ' at line 1067 is the sole unspaced
           instance. Suggest 'に 3方マージ'.
         - suggest-msgstr: "リポジトリに 3方マージを実行するために必要な blob がありません。"

    140. "revert commits onto given branch"
         - Severity: P2
         - description: Terminology consistency: the revert operation is kept
           English throughout this file (revert に失敗しました, revert はすでに進行中です, revert
           または cherry-pick シーケンス, 進行中の revert はありません). リバート at line 13353 is the
           sole katakana outlier. Suggest keeping revert.
         - suggest-msgstr: "指定したブランチ上にコミットを revert する"

    141. "revision argument '%s' is a %s, not a commit-ish"
         - Severity: P2
         - description: Terminology consistency: 'commit-ish' in prose is
           rendered コミット-ish in the dominant usage (7 translated lines vs 2
           English outliers; the sibling 'command expects a committish' was
           already aligned, and 'option '%s' and commit-ish cannot be used
           together' uses コミット-ish). This entry (line 9056) keeps commit-ish in
           English. Suggest コミット-ish.
         - suggest-msgstr: "リビジョン引数 '%s' は %s であり、コミット-ish ではありません"

    142. "show full pre- and post-image object names on the \\\"index\\\" lines"
         - Severity: P2
         - description: English residue / terminology consistency: 'pre-image' is
           rendered 変更前イメージ in the sibling entry 'omit preimage of deletion'
           (line 18387). This entry (line 18321) leaves 'before/after' in English
           inside Japanese prose. Suggest 変更前/変更後イメージ.
         - suggest-msgstr: "\\\"index\\\" 行に変更前/変更後イメージの完全なオブジェクト名を表示する"

    143. "show the email address of each author"
         - Severity: P2
         - description: Terminology consistency: 'author' is rendered 作者 in the
           dominant prose usage across this file (16 vs 作成者 outliers being
           aligned; e.g. 'show author email instead of name' in this same command
           uses 作者, and the 'author' placeholder / 'no author found' / 'ignore
           author date' fixes). This shortlog option help (line 13911) uses 作成者.
           Suggest 作者.
         - suggest-msgstr: "各作者のメールアドレスを表示する"

    144. "show the surrounding function"
         - Severity: P2
         - description: Semantic reversal: this is the help for git grep
           -W/--function-context (builtin/grep.c:1123), which shows the whole
           function body SURROUNDING each match. The current wording
           '関数の前後の行を表示する' says 'show lines before and after the function',
           inverting the relationship (lines around the function instead of the
           function around the match). Suggest making the function the shown
           object.
         - suggest-msgstr: "一致箇所を取り囲む関数を表示する"

    145. "sort output according to the number of commits per author"
         - Severity: P2
         - description: Terminology consistency: 'author' is rendered 作者 in the
           dominant prose usage across this file (16 vs 作成者 outliers being
           aligned; e.g. 'show the email address of each author' and 'show author
           email instead of name' in this same shortlog command use 作者). This
           option help (line 13905) uses 作成者. Suggest 作者.
         - suggest-msgstr: "作者ごとのコミット数に従って出力をソートする"

    146. "stripping invalid signature for commit '%.*s'\\n  allegedly by %s"
         - Severity: P2
         - description: Lost nuance / family inconsistency: 'allegedly by %s'
           means the signature CLAIMS this signer (unverified). The parallel
           'replacing invalid signature ... allegedly by %s' family renders this
           as 署名者 (自称), but these stripping variants drop (自称), stating the
           signer as fact. The colon style here is already correct (' : '); add
           (自称) to match the replacing family.
         - suggest-msgstr: "コミット '%.*s' の無効な署名を削除しています\\n  署名者 (自称) : %s"

    147. "stripping invalid signature for commit '%.100s...'\\n  allegedly by %s"
         - Severity: P2
         - description: Lost nuance / family inconsistency, same as the '%.*s'
           stripping variant: 'allegedly by' should keep the (自称) hedge used by
           the parallel 'replacing invalid signature' family. Suggest 署名者 (自称) :
           %s.
         - suggest-msgstr: "コミット '%.100s...' の無効な署名を削除しています\\n  署名者 (自称) : %s"

    148. "stripping invalid signature for commit\\n  allegedly by %s"
         - Severity: P2
         - description: Lost nuance / family inconsistency, same as the two
           quoted-commit stripping variants: 'allegedly by' should keep the (自称)
           hedge used by the parallel 'replacing invalid signature' family.
           Suggest 署名者 (自称) : %s.
         - suggest-msgstr: "コミットの無効な署名を削除しています\\n  署名者 (自称) : %s"

    149. "submodule '%s': cannot create branch '%s'"
         - Severity: P2
         - description: Label-separator colon style inconsistency, same family as
           'submodule '%s': unable to find submodule': bare ': ' vs file-wide ' :
           ' (~657 occurrences). Line 1864. Suggest ' : '.
         - suggest-msgstr: "サブモジュール '%s' : ブランチ '%s' を作成できません"

    150. "submodule '%s': unable to find submodule"
         - Severity: P2
         - description: Label-separator colon style inconsistency. The file-wide
           dominant style for label separators is ' : ' (spaced colon, ~657
           occurrences). This entry (line 1852) uses a bare ': ' after the quoted
           submodule path. Suggest ' : '.
         - suggest-msgstr: "サブモジュール '%s' : サブモジュールが見つかりません"

    151. "suppress output of entering each submodule command"
         - Severity: P2
         - description: Readability: 'entering each submodule command' refers to
           the 'Entering <submodule>' progress messages printed when descending
           into each submodule. Rendering the gerund as the noun 入り口 ('entrance')
           gives 'コマンドへの入り口の出力' ('output of the entrance to the command'), which
           is obscure. Suggest a temporal rendering.
         - suggest-msgstr: "各サブモジュールへの進入時の出力を抑制する"

    152. "synonym for --dirstat=files,<param1>,<param2>..."
         - Severity: P2
         - description: Redundant trailing ellipsis: the '...' belongs to the
           syntax token (--dirstat=files,<param1>,<param2>...) and is already
           preserved there; appending another '...' after 同義語 (line 18276)
           duplicates it and is not in the source. All sibling 'synonym for'
           entries end with の同義語 alone. Remove the trailing '...'.
         - suggest-msgstr: "--dirstat=files,<パラメータ1>,<パラメータ2>... の同義語"

    153. "the commit is authored by me now (used with -C/-c/--amend)"
         - Severity: P2
         - description: Terminology consistency: 'author' is rendered as 作者 in
           the dominant convention of this file (16 occurrences) while 作成者 is a
           minority variant being normalized. This is the git commit
           --reset-author option description (po/ja.po line 5261); sibling
           entries such as 'override the author for the commit' and 'author'
           placeholder were already flagged for the same reason. Use 作者 for prose
           references to the commit author.
         - suggest-msgstr: "コミットの作者を自分に設定する (-C/-c/--amend と併用)"

    154. "too many nested lazy fetches (%d); is a promisor remote pointing at the
           repository itself?"
         - Severity: P2
         - description: Terminology consistency: the verb/noun 'fetch' is
           uniformly rendered 取得 throughout the file (140+ occurrences); フェッチ
           appears only here. The direct sibling message 'lazy fetching disabled;
           some objects may not be available' (line 21442) is translated
           遅延取得が無効になっています, so this entry is an isolated outlier even within its
           own lazy-fetch pair. Align with 遅延取得.
         - suggest-msgstr: "ネストした遅延取得が多すぎます (%d)。promisor リモートがリポジトリ自身を指していませんか?"

    155. "trailers file contains empty line"
         - Severity: P2
         - description: Terminology consistency: 'trailer' is rendered トレーラ (14
           occurrences, dominant) versus トレーラー (4 occurrences, being normalized).
           The standalone 'trailer' and 'trailer(s) to add' entries use トレーラ.
           Align this trailers-file message with the dominant form.
         - suggest-msgstr: "トレーラファイルに空行が含まれています"

    156. "trailers file is empty"
         - Severity: P2
         - description: Terminology consistency: same トレーラー → トレーラ normalization
           as the sibling 'trailers file contains empty line' and 'cannot read
           trailers files' entries; トレーラ is the dominant rendering (14 vs 4).
         - suggest-msgstr: "トレーラファイルが空です"

    157. "unexpected wanted-ref: '%s'"
         - Severity: P2
         - description: Label-separator colon style inconsistency: the file-wide
           dominant style is ' : ' (~657 occurrences). This entry (line 18936)
           keeps a bare ': ' after the protocol term wanted-ref; the sibling
           'unexpected line: '%s'' uses ' : '. wanted-ref here is a label, not a
           program-name or argument prefix. Suggest ' : '.
         - suggest-msgstr: "予期しない wanted-ref : '%s'"

    158. "unknown -s/--strategy: %s"
         - Severity: P2
         - description: Label-separator colon style inconsistency: bare ': '
           after the option token vs file-wide ' : ' (~657 occurrences). Line
           10668 (builtin/notes.c:952 error message); sibling 'unknown --mirror
           argument: %s' and 'unknown last-modified argument: %s' use ' : '.
           Suggest ' : '.
         - suggest-msgstr: "不明な -s/--strategy : %s"

    159. "unknown non-ascii option in string: `%s'"
         - Severity: P2
         - description: Quote style deviation: msgid uses GNU-style `%s' but
           msgstr renders `%s` with a closing backtick. The colon style here is
           already correct (' : '); only the closing quote needs restoring to
           `%s'.
         - suggest-msgstr: "文字列内に不明な非 ASCII オプションがあります : `%s'"

    160. "unknown option `%s'"
         - Severity: P2
         - description: Quote style deviation: the msgid uses GNU-style quotes
           `%s' (opening backtick, closing apostrophe), which the file preserves
           in ~967 entries, but the msgstr changes the closing apostrophe to a
           backtick `%s`. Same deviation family as the three 'option `%s`
           expects' entries already flagged. Keep `%s'.
         - suggest-msgstr: "不明なオプション `%s'"

    161. "unknown switch `%c'"
         - Severity: P2
         - description: Quote style deviation: msgid uses GNU-style `%c' but
           msgstr renders `%c` with a closing backtick. Same family as the
           flagged `%s' -> `%s` deviations (this one involves %c). Keep `%c'.
         - suggest-msgstr: "不明なスイッチ `%c'"

    162. "unpack unreachable objects newer than <time>"
         - Severity: P2
         - description: Terminology consistency: the verb 'unpack' is rendered 展開
           throughout the file (20 occurrences, e.g. 'unable to unpack header of
           %s'); アンパック appears only here (line 11042, git unpack-objects option
           help). The remote-unpack-status family uses 解凍 (3x, separate protected
           cluster). Align this prose verb with 展開.
         - suggest-msgstr: "<時間> より新しい到達不能オブジェクトを展開する"

    163. "use a bitmap index if available to speed up counting objects"
         - Severity: P2
         - description: Readability: 'オブジェクト計数高速化' stacks four nouns (object +
           counting + speed-up) into a single cramped compound, which is hard to
           parse. The source is a verbal phrase 'to speed up counting objects'.
           Suggest unpacking it into a verb phrase while keeping the established
           計数 rendering for 'counting'.
         - suggest-msgstr: "利用可能な場合、オブジェクトの計数を高速化するためにビットマップインデックスを使用する"

For full review details, see the report JSON file

