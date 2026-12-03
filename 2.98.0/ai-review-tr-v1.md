🔍 Review Report

  - Review score: 98/100
  - Total entries: 603
  - Perfect (no issue): 571
  - With issues: 32

  - Critical (P0): 0
  - Major (P1): 6
  - Minor (P2): 26

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. "  (commit or discard the untracked or modified content in submodules)"
     - Severity: P1
     - description: 术语错误：此处 commit 为动词（提交/记录），应译作“işleyin”，译文“gönder”（发送）把
       commit 误当成 push。
     - suggest-msgstr: "  (alt modüllerdeki izlenmeyen/değiştirilen içeriği
       işleyin veya at)"

  2. "GPG-sign rewritten commits"
     - Severity: P1
     - description: 语义错误：原文是祈使动作“对重写后的提交进行 GPG 签名”，译文误解为“由 GPG-sign 重写的提交”。
     - suggest-msgstr: "Yeniden yazılan işlemeleri GPG ile imzala"

  3. "Note: switching to '%s'.\\n\\nYou are in 'detached HEAD' state. You can
       look around, make experimental\\nchanges and commit them, and you can
       discard any commits you make in this\\nstate without impacting any
       branches by switching back to a branch.\\n\\nIf you want to create a new
       branch to retain commits you create, you may\\ndo so (now or later) by
       using -c with the switch command. Example:\\n\\n  git switch -c
       <new-branch-name>\\n\\nOr undo this operation with:\\n\\n  git switch
       -\\n\\nTurn off this advice by setting config variable
       advice.detachedHead to false\\n\\n"
     - Severity: P1
     - description: 术语错误：“commit
       them”应译为“işleyebilir”（提交），译文“gönderebilir”（发送）把 commit 误当成 push。
     - suggest-msgstr: "Not: Şuraya geçiliyor: \\\"%s\\\".\\n\\nŞu anda 'ayrık
       HEAD' durumundasınız. Oraya buraya bakabilir, deneysel\\ndeğişiklikler
       yapıp işleyebilir veya başka bir dala geçerek yaptığınız\\ntüm
       işlemeleri başka hiçbir dala etki etmeden geri
       alabilirsiniz.\\n\\nYaptığınız işlemeleri korumak için yeni bir dal
       oluşturmak isterseniz bunu\\nşimdi veya daha sonra switch komutuna -c
       ekleyerek yapabilirsiniz. Örnek:\\n\\n\\tgit switch -c
       <yeni-dal-adı>\\n\\nBu işlemi şununla geri alabilirsiniz:\\n\\n\\tgit
       switch -\\n\\nBu öğüdü advice.detachedHead yapılandırma değişkenini
       false yaparak\\nkapatabilirsiniz.\\n\\n"

  4. "cannot squash %s (%s) that does not target base commit without '--edit'"
     - Severity: P1
     - description: 语义反转：原文为“不指向基准提交（does not target base commit）的提交”才无法在无
       --edit 时压缩，译文漏掉否定，变成了“指向基准提交的”。
     - suggest-msgstr: "\\\"--edit\\\" olmadan taban işlemeyi hedef almayan %s
       (%s) tıkıştırılamıyor"

  5. "use the commit stored in the index instead of the submodule HEAD"
     - Severity: P1
     - description: 语义错误：原文是“使用索引中的提交，而不是子模块 HEAD
       中的提交”，译文误写成“为了比较……”，既丢失“使用”也曲解了 instead of。
     - suggest-msgstr: "alt modül HEAD'i yerine indekste depolanan işlemeyi
       kullan"

  6. "warning: command update mode suggested for submodule '%s'\\n"
     - Severity: P1
     - description: 语义反转：原文“suggested”是“建议（öneriliyor）”，译文写成“önerilmiyor”（不建议），含
       义相反。
     - suggest-msgstr: "uyarı: '%s' alt modülü için komut güncellemesi
       öneriliyor\\n"

  7. "%s must be between 0 (exclusive) and 1, using default"
     - Severity: P2
     - description: “(exclusive)”译为“(0 dışında)”冗余且语义不清，标准译法为“(hariç)”。
     - suggest-msgstr: "%s, 0 (hariç) ve 1 arasında olmalıdır, varsayılan
       kullanılıyor"

  8. "%s must be non-negative, using default"
     - Severity: P2
     - description: “negatif dışı”不规范，且与同文件其他条目使用的“negatif olmayan”不一致，应统一。
     - suggest-msgstr: "%s negatif olmayan bir değer olmalı, varsayılan değer
       kullanılıyor"

  9. "Prompt help:\\n1          - select a single item\\n3-5        - select a
       range of items\\n2-3,6-9    - select multiple ranges\\nfoo        -
       select item based on unique prefix\\n-...       - unselect specified
       items\\n*          - choose all items\\n           - (empty) finish
       selecting\\n"
     - Severity: P2
     - description: 一致性：“range”在上一提示中译为“aralık”，此处却用“erim”，同一界面内不一致。
     - suggest-msgstr: "İstem yardımı:\\n1          - tek bir öge seç\\n3-5
       - bir öge aralığı seç\\n2-3,6-9    - birden çok aralık seç\\nfoo
       - benzersiz ön eke dayanarak bir öge seç\\n-...       - belirtilen
       ögelerin seçimini kaldır\\n*          - tüm ögeleri seç\\n           -
       (boş) seçimi bitir\\n"

  10. "Submodule '%s' (%s) unregistered for path '%s'\\n"
      - Severity: P2
      - description: 语义偏差：“unregistered”表示已注销/移除注册，译文“kaydı
        yapılmamış”（尚未注册）含义不同，且与“registered for path”条目应对应。
      - suggest-msgstr: "'%s' alt modülü (%s), '%s' yolundan kaydı
        kaldırıldı\\n"

  11. "The destination you provided is not a full refname (i.e.,\\nstarting
        with \\\"refs/\\\"). We tried to guess what you meant by:\\n\\n-
        Looking for a ref that matches '%s' on the remote side.\\n- Checking if
        the <src> being pushed ('%s')\\n  is a ref in
        \\\"refs/{heads,tags}/\\\". If so we add a corresponding\\n
        refs/{heads,tags}/ prefix on the remote side.\\n\\nNeither worked, so
        we gave up. You must fully qualify the ref."
      - Severity: P2
      - description: 术语与格式：refname 应为“başvuru adı”（“başvuru belirteci”是
        refspec）；destination 应为“hedef”而非“kaynak”；括号“(örneğin …)”缺少右括号。
      - suggest-msgstr: "Sağladığınız hedef tam bir başvuru adı değil (örneğin
        \\\"refs/\\\"\\nile başlamıyor). Bununla ne demek istediğinizi anlamaya
        çalıştık:\\n\\n- Uzak konumda '%s' ile eşleşen bir başvuru aradık.\\n-
        İtilen <kaynak>'ın ('%s') \\\"refs/{heads,tags}/\\\" içinde bir\\n
        başvuru olup olmadığına baktık. Eğer öyleyse uzak konum tarafında\\n
        eşleşen bir refs/{heads,tags}/ ön eki ekledik.\\n\\nHiçbiri işe
        yaramadı, biz de bıraktık. Başvuruyu tam olarak nitelendirmelisiniz."

  12. "The upstream branch of your current branch does not match\\nthe name of
        your current branch.  To push to the upstream branch\\non the remote,
        use\\n\\n    git push %s HEAD:%s\\n\\nTo push to the branch of the same
        name on the remote, use\\n\\n    git push %s HEAD\\n%s%s"
      - Severity: P2
      - description: 拼写一致性：术语表中 upstream 为“üst kaynak”（两词），此处误连写为“üstkaynağa”。
      - suggest-msgstr: "Geçerli dalınızın üst kaynak dalı, geçerli dalınızın
        adıyla\\neşleşmiyor. Uzak konumdaki üst kaynağa itmek için şunu
        kullanın:\\n\\n    git push %s HEAD:%s\\n\\nUzak konumdaki aynı adlı
        dala itmek içinse şunu kullanın:\\n\\n    git push %s HEAD\\n%s%s"

  13. "You are in the middle of an am session."
      - Severity: P2
      - description: 译文添加了原文没有的“(öhm)”拟声注释，会干扰用户理解；直接保留命令名“am”即可。
      - suggest-msgstr: "Bir \\\"am\\\" oturumunun tam ortasındasınız."

  14. "You're on a case-insensitive filesystem, and the remote you are\\ntrying
        to fetch from has references that only differ in casing. It\\nis
        impossible to store such references with the 'files' backend. You\\ncan
        either accept this as-is, in which case you won't be able to\\nstore
        all remote references on disk. Or you can alternatively\\nmigrate your
        repository to use the 'reftable' backend with the\\nfollowing
        command:\\n\\n    git refs migrate
        --ref-storage-format=reftable\\n\\nPlease keep in mind that not all
        implementations of Git support this\\nnew format yet. So if you use
        tools other than Git to access this\\nrepository it may not be an
        option to migrate to reftables.\\n"
      - Severity: P2
      - description: 语法与一致性:“Git'ten farklı bir
        araçlar”中“bir”与复数“araçlar”冲突；“reftable”在前文保留原文，结尾却译作“başvuru
        tabloları”；“may not be an option”译为“değildir”丢失了“可能”语气。
      - suggest-msgstr: "Büyük/küçük harfe duyarsız bir dosya sistemindesiniz
        ve getirmeye\\nçalıştığınız uzak konumda harf biçiminden dolayı farklar
        içeren\\nbaşvurular var. Bu tür başvuruları \\\"files\\\" arka ucuyla
        depolamak\\nolanaklı değildir. Bunu ya olduğu gibi kabul edebilir (bu
        durumda\\ntüm uzak başvuruları diskte depolayamazsınız) ya da
        alternatif\\nolarak deponuzu aşağıdaki komutla \\\"reftable\\\" arka
        ucuna geçirerek\\nbunu çözebilirsiniz:\\n\\n\\tgit refs migrate
        --ref-storage-format=reftable\\n\\nLütfen Git'in tüm gerçeklemelerinin
        bu yeni biçimi henüz\\ndesteklemediğini not edin. Bu depoya erişmek
        için Git dışında\\naraçlar kullanıyorsanız reftable'a göç etmek uygun
        bir seçenek\\nolmayabilir.\\n"

  15. "allow to print `undefined` names (default)"
      - Severity: P2
      - description: `undefined` 是 name-rev
        实际输出的字面标记，不应翻译为“tanımlanmayan”，否则会误导用户；应保留原文与反引号。
      - suggest-msgstr: "`undefined` adların yazdırılmasına izin ver
        (varsayılan)"

  16. "cannot clone submodule '%s' without a URL"
      - Severity: P2
      - description: 术语不一致：clone 在本文件统一译为“klonla-”，此处误用“içe aktar-”（导入）。
      - suggest-msgstr: "bir URL olmadan '%s' alt modülü klonlanamıyor"

  17. "command expects a revision range"
      - Severity: P2
      - description: 一致性：range 在本文件其他条目译为“aralık”，此处用“erim”，建议统一为“revizyon
        aralığı”。
      - suggest-msgstr: "komut, bir revizyon aralığı bekler"

  18. "exceeded maximum allowed tree depth"
      - Severity: P2
      - description: 误译：depth 意为“深度”，译作“büyüklük”（大小/规模）改变了含义；本文件其他条目也使用“ağaç
        derinliği”。
      - suggest-msgstr: "izin verilen azami ağaç derinliği aşıldı"

  19. "failed to get default branch for '%s'"
      - Severity: P2
      - description: 标点错误：引号后多了一个撇号，应为 "%s" için（同文件其他条目均无此撇号）。
      - suggest-msgstr: "\\\"%s\\\" için varsayılan dal alınamadı"

  20. "git config get [<file-option>] [<display-option>] [--includes] [--all]
        [--regexp] [--value=<pattern>] [--fixed-value] [--default=<default>]
        [--url=<url>] <name>"
      - Severity: P2
      - description: 占位符未翻译：相邻条目把 <display-option> 译为
        <görüntü-seçeneği>，此处却保留英文，前后不一致。
      - suggest-msgstr: "git config get [<dosya-seçeneği>] [<görüntü-seçeneği>]
        [--includes] [--all] [--regexp] [--value=<dizgi>] [--fixed-value]
        [--default=<varsayılan>] [--url=<url>] <ad>"

  21. "git history split <commit> [--dry-run] [--update-refs=(branches|head)]
        [--[no-]gpg-sign[=<key-id>]] [--] [<pathspec>...]"
      - Severity: P2
      - description: 术语不一致：同组条目（drop/fixup/reword/squash）均将 <key-id> 译为
        <anahtar-kimliği>，此处用了 <anahtar-belirteci>。
      - suggest-msgstr: "git history split <işleme> [--dry-run]
        [--update-refs=(branches|head)]\\n
        [--[no-]gpg-sign[=<anahtar-kimliği>]] [--] [<yol-belirteci>...]"

  22. "hook.jobs must be a positive integer or -1, ignoring: '%s'"
      - Severity: P2
      - description: 语法错误：“-1 olmayı”应为“-1 olmalı”（动词被误写成名词宾格）。
      - suggest-msgstr: "hook.jobs, pozitif bir tam sayı veya -1 olmalı, yok
        sayılıyor: \\\"%s\\\""

  23. "ignore changes to submodules, optional when: all, dirty, untracked.
        (Default: all)"
      - Severity: P2
      - description: 表达生硬：“optional when”直译为“isteğe bağlı ne zaman”，语义不通，应为“şu
        durumlarda isteğe bağlı”。
      - suggest-msgstr: "alt modüllere olan değişiklikleri yok say, şu
        durumlarda isteğe bağlı: all (hepsi), dirty (kirli), untracked
        (izlenmeyen) (varsayılan: all)"

  24. "ignoring overly large gitattributes file '%s'"
      - Severity: P2
      - description: 重复词：“dosyası”出现两次，应为“gitattributes dosyası "%s" yok
        sayılıyor”。
      - suggest-msgstr: "pek büyük gitattributes dosyası \\\"%s\\\" yok
        sayılıyor"

  25. "ignoring overly large ignore-revs file '%s'"
      - Severity: P2
      - description: 重复词：“dosyası”出现两次，应删除多余的一处。
      - suggest-msgstr: "pek büyük ignore-revs dosyası \\\"%s\\\" yok sayılıyor"

  26. "ignoring suspicious submodule name: %s"
      - Severity: P2
      - description: 漏译：原文为“suspicious submodule name”（可疑的子模块名称），译文漏掉“adı”（名称）。
      - suggest-msgstr: "kuşku doğuran alt modül adı yok sayılıyor: %s"

  27. "missing space after > in ident string: %s"
      - Severity: P2
      - description: 方向错误：原文为“>​ 之后缺少空格（after >）”，译文写成“>
        之前（öncesi）”，应为“sonrası”。
      - suggest-msgstr: "kimlik dizgesinde > sonrası boşluk eksik: %s"

  28. "not setting branch '%s' as its own upstream"
      - Severity: P2
      - description: 语气错误：这是提示“未将分支设为其自身上游”的动作说明，不是“无法设置（ayarlanamaz）”；且相邻条目均用“a
        yarlanmıyor”，应统一。
      - suggest-msgstr: "\\\"%s\\\" dalı kendi üst kaynağı olarak ayarlanmıyor"

  29. "prefixed path to initial superproject"
      - Severity: P2
      - description: 句式错误：这是选项帮助文本（名词短语“带前缀的初始超级项目路径”），译文却写成过去时句子“路径被前缀到初始超级项目”。
      - suggest-msgstr: "ilk üst projeye ön eklenmiş yol"

  30. "show the given destination prefix instead of \\\"b/\\\""
      - Severity: P2
      - description: 误译与格式：destination
        应为“hedef”（源/目标），此处误作“kaynak”（source）；且“\"b/\"”与“yerine”之间缺空格。
      - suggest-msgstr: "\\\"b/\\\" yerine verilmiş hedef ön ekini göster"

  31. "unknown ref storage format specified via %s: '%s'"
      - Severity: P2
      - description: 拼写错误：“belirtilmeş”应为“belirtilmiş”（与同组条目保持一致）。
      - suggest-msgstr: "%s ile belirtilmiş bilinmeyen başvuru depolama biçimi:
        \\\"%s\\\""

  32. "use default prefixes a/ and b/"
      - Severity: P2
      - description: 误译：原文意为“使用默认前缀 a/ 和 b/”，译文多出“ögelerinin”（条目的），把 a/、b/
        变成了“条目的前缀”。
      - suggest-msgstr: "a/ ve b/ varsayılan ön eklerini kullan"

For full review details, see the report JSON file

