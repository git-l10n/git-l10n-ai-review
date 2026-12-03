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
     - description: Terminology error: commit is a verb (record) here and should be
       “işleyin”; the translation “gönder” (send) mistakes commit for push.
     - suggest-msgstr: "  (alt modüllerdeki izlenmeyen/değiştirilen içeriği
       işleyin veya at)"

  2. "GPG-sign rewritten commits"
     - Severity: P1
     - description: Semantic error: the original is the imperative “GPG-sign the
       rewritten commits”; the translation misreads it as “commits rewritten by
       GPG-sign”.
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
     - description: Terminology error: “commit them” should be “işleyebilir”
       (commit); the translation “gönderebilir” (send) mistakes commit for push.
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
     - description: Semantic inversion: the original means commits that do NOT
       target the base commit cannot be squashed without --edit; the translation
       drops the negation and says “that target”.
     - suggest-msgstr: "\\\"--edit\\\" olmadan taban işlemeyi hedef almayan %s
       (%s) tıkıştırılamıyor"

  5. "use the commit stored in the index instead of the submodule HEAD"
     - Severity: P1
     - description: Semantic error: the original means “use the commit stored in
       the index instead of the submodule HEAD commit”; the translation says
       “to compare…”, losing “use” and distorting instead of.
     - suggest-msgstr: "alt modül HEAD'i yerine indekste depolanan işlemeyi
       kullan"

  6. "warning: command update mode suggested for submodule '%s'\\n"
     - Severity: P1
     - description: Semantic inversion: “suggested” means “recommended
       (öneriliyor)”, but the translation says “önerilmiyor” (not recommended),
       the opposite meaning.
     - suggest-msgstr: "uyarı: '%s' alt modülü için komut güncellemesi
       öneriliyor\\n"

  7. "%s must be between 0 (exclusive) and 1, using default"
     - Severity: P2
     - description: “(exclusive)” is rendered as “(0 dışında)”, which is redundant
       and unclear; the standard rendering is “(hariç)”.
     - suggest-msgstr: "%s, 0 (hariç) ve 1 arasında olmalıdır, varsayılan
       kullanılıyor"

  8. "%s must be non-negative, using default"
     - Severity: P2
     - description: “negatif dışı” is non-standard and inconsistent with
       “negatif olmayan” used by other entries in the file; unify them.
     - suggest-msgstr: "%s negatif olmayan bir değer olmalı, varsayılan değer
       kullanılıyor"

  9. "Prompt help:\\n1          - select a single item\\n3-5        - select a
       range of items\\n2-3,6-9    - select multiple ranges\\nfoo        -
       select item based on unique prefix\\n-...       - unselect specified
       items\\n*          - choose all items\\n           - (empty) finish
       selecting\\n"
     - Severity: P2
     - description: Consistency: “range” was rendered “aralık” in the previous
       prompt but is “erim” here, inconsistent within the same interface.
     - suggest-msgstr: "İstem yardımı:\\n1          - tek bir öge seç\\n3-5
       - bir öge aralığı seç\\n2-3,6-9    - birden çok aralık seç\\nfoo
       - benzersiz ön eke dayanarak bir öge seç\\n-...       - belirtilen
       ögelerin seçimini kaldır\\n*          - tüm ögeleri seç\\n           -
       (boş) seçimi bitir\\n"

  10. "Submodule '%s' (%s) unregistered for path '%s'\\n"
      - Severity: P2
      - description: Semantic mismatch: “unregistered” means deregistered or
        removed from registration; “kaydı yapılmamış” (not yet registered) has a
        different meaning and should correspond to the “registered for path”
        entry.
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
      - description: Terminology and formatting: refname should be “başvuru adı”
        (“başvuru belirteci” is refspec); destination should be “hedef”, not
        “kaynak”; the parenthesis “(örneğin …)” is missing its closing bracket.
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
      - description: Spelling consistency: the glossary uses “üst kaynak” (two
        words) for upstream, but it is misspelled as the single word
        “üstkaynağa” here.
      - suggest-msgstr: "Geçerli dalınızın üst kaynak dalı, geçerli dalınızın
        adıyla\\neşleşmiyor. Uzak konumdaki üst kaynağa itmek için şunu
        kullanın:\\n\\n    git push %s HEAD:%s\\n\\nUzak konumdaki aynı adlı
        dala itmek içinse şunu kullanın:\\n\\n    git push %s HEAD\\n%s%s"

  13. "You are in the middle of an am session."
      - Severity: P2
      - description: The translation adds an “(öhm)” onomatopoeia absent from
        the original, which distracts users; keep the command name “am” as-is.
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
      - description: Grammar and consistency: “Git'ten farklı bir araçlar”
        conflicts (“bir” with the plural “araçlar”); “reftable” is kept as-is
        earlier but translated “başvuru tabloları” at the end; “may not be an
        option” loses the “may” modality by becoming “değildir”.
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
      - description: `undefined` is the literal marker emitted by name-rev and
        must not be translated as “tanımlanmayan”, which would mislead users;
        keep the original and the backticks.
      - suggest-msgstr: "`undefined` adların yazdırılmasına izin ver
        (varsayılan)"

  16. "cannot clone submodule '%s' without a URL"
      - Severity: P2
      - description: Terminology inconsistency: clone is uniformly “klonla-” in
        this file, but “içe aktar-” (import) is used here.
      - suggest-msgstr: "bir URL olmadan '%s' alt modülü klonlanamıyor"

  17. "command expects a revision range"
      - Severity: P2
      - description: Consistency: range is rendered “aralık” in other entries of
        this file but “erim” here; unify as “revizyon aralığı”.
      - suggest-msgstr: "komut, bir revizyon aralığı bekler"

  18. "exceeded maximum allowed tree depth"
      - Severity: P2
      - description: Mistranslation: depth means “derinlik” (depth);
        “büyüklük” (size/scale) changes the meaning. Other entries in the file
        also use “ağaç derinliği”.
      - suggest-msgstr: "izin verilen azami ağaç derinliği aşıldı"

  19. "failed to get default branch for '%s'"
      - Severity: P2
      - description: Punctuation error: there is an extra apostrophe after the
        quote; it should be "%s" için (other entries in the file have no such
        apostrophe).
      - suggest-msgstr: "\\\"%s\\\" için varsayılan dal alınamadı"

  20. "git config get [<file-option>] [<display-option>] [--includes] [--all]
        [--regexp] [--value=<pattern>] [--fixed-value] [--default=<default>]
        [--url=<url>] <name>"
      - Severity: P2
      - description: Untranslated placeholder: the adjacent entry renders
        <display-option> as <görüntü-seçeneği>, but it is left in English here,
        inconsistent.
      - suggest-msgstr: "git config get [<dosya-seçeneği>] [<görüntü-seçeneği>]
        [--includes] [--all] [--regexp] [--value=<dizgi>] [--fixed-value]
        [--default=<varsayılan>] [--url=<url>] <ad>"

  21. "git history split <commit> [--dry-run] [--update-refs=(branches|head)]
        [--[no-]gpg-sign[=<key-id>]] [--] [<pathspec>...]"
      - Severity: P2
      - description: Terminology inconsistency: sibling entries (drop/fixup/
        reword/squash) all render <key-id> as <anahtar-kimliği>, but
        <anahtar-belirteci> is used here.
      - suggest-msgstr: "git history split <işleme> [--dry-run]
        [--update-refs=(branches|head)]\\n
        [--[no-]gpg-sign[=<anahtar-kimliği>]] [--] [<yol-belirteci>...]"

  22. "hook.jobs must be a positive integer or -1, ignoring: '%s'"
      - Severity: P2
      - description: Grammar error: “-1 olmayı” should be “-1 olmalı” (the verb
        was mistakenly written as an accusative noun).
      - suggest-msgstr: "hook.jobs, pozitif bir tam sayı veya -1 olmalı, yok
        sayılıyor: \\\"%s\\\""

  23. "ignore changes to submodules, optional when: all, dirty, untracked.
        (Default: all)"
      - Severity: P2
      - description: Awkward phrasing: “optional when” is literally rendered
        “isteğe bağlı ne zaman”, which is ungrammatical; it should be “şu
        durumlarda isteğe bağlı”.
      - suggest-msgstr: "alt modüllere olan değişiklikleri yok say, şu
        durumlarda isteğe bağlı: all (hepsi), dirty (kirli), untracked
        (izlenmeyen) (varsayılan: all)"

  24. "ignoring overly large gitattributes file '%s'"
      - Severity: P2
      - description: Duplicated word: “dosyası” appears twice; it should be
        “gitattributes dosyası "%s" yok sayılıyor”.
      - suggest-msgstr: "pek büyük gitattributes dosyası \\\"%s\\\" yok
        sayılıyor"

  25. "ignoring overly large ignore-revs file '%s'"
      - Severity: P2
      - description: Duplicated word: “dosyası” appears twice; remove the extra
        occurrence.
      - suggest-msgstr: "pek büyük ignore-revs dosyası \\\"%s\\\" yok sayılıyor"

  26. "ignoring suspicious submodule name: %s"
      - Severity: P2
      - description: Omission: the original “suspicious submodule name” includes
        “adı” (name), which the translation drops.
      - suggest-msgstr: "kuşku doğuran alt modül adı yok sayılıyor: %s"

  27. "missing space after > in ident string: %s"
      - Severity: P2
      - description: Direction error: the original says a space is missing after
        “>” (after >), but the translation says “öncesi” (before); it should be
        “sonrası”.
      - suggest-msgstr: "kimlik dizgesinde > sonrası boşluk eksik: %s"

  28. "not setting branch '%s' as its own upstream"
      - Severity: P2
      - description: Wrong tone: this states the action “not setting the branch
        as its own upstream”, not “cannot be set (ayarlanamaz)”; adjacent
        entries use “ayarlanmıyor”, so unify.
      - suggest-msgstr: "\\\"%s\\\" dalı kendi üst kaynağı olarak ayarlanmıyor"

  29. "prefixed path to initial superproject"
      - Severity: P2
      - description: Sentence-form error: this is option help text (the noun
        phrase “prefixed path to the initial superproject”), but the
        translation renders it as a past-tense sentence “the path was prefixed
        to the initial superproject”.
      - suggest-msgstr: "ilk üst projeye ön eklenmiş yol"

  30. "show the given destination prefix instead of \\\"b/\\\""
      - Severity: P2
      - description: Mistranslation and formatting: destination should be “hedef”
        (target), but is wrongly “kaynak” (source); a space is also missing
        between “\"b/\"” and “yerine”.
      - suggest-msgstr: "\\\"b/\\\" yerine verilmiş hedef ön ekini göster"

  31. "unknown ref storage format specified via %s: '%s'"
      - Severity: P2
      - description: Spelling error: “belirtilmeş” should be “belirtilmiş”
        (consistent with sibling entries).
      - suggest-msgstr: "%s ile belirtilmiş bilinmeyen başvuru depolama biçimi:
        \\\"%s\\\""

  32. "use default prefixes a/ and b/"
      - Severity: P2
      - description: Mistranslation: the original means “use the default prefixes
        a/ and b/”; the translation adds “ögelerinin” (of entries), turning a/
        and b/ into “the prefixes of entries”.
      - suggest-msgstr: "a/ ve b/ varsayılan ön eklerini kullan"

For full review details, see the report JSON file

