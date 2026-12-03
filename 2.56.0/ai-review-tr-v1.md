🔍 Review Report

  - Review score: 95/100
  - Total entries: 221
  - Perfect (no issue): 196
  - With issues: 25

  - Critical (score 0): 0
  - Major (score 1): 9
  - Minor (score 2): 16

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (score < 3)

    1. "--drop-filtered requires a promisor remote"
       - score: 1
       - description: Typo garbles a glossary term: 'vaatçi uzat konum' should be
         'vaatçi uzak konum' (promisor remote). 'uzat' is a different Turkish
         word ('extend'), making the phrase nonsensical; the file consistently
         uses 'vaatçi uzak konum' elsewhere (6 occurrences).
       - suggest-msgstr: "--drop-filtered, bir vaatçi uzak konum gerektiriyor"

    2. "--missing-only requires --missing=print or --missing=print-info"
       - score: 1
       - description: Option name corrupted: '--missing-print' must be
         '--missing=print' ('=' mistyped as '-'). The sibling option in the same
         sentence, '--missing=print-info', is correct, which makes the corruption
         visible and copy-paste of the wrong option likely.
       - suggest-msgstr: "--missing-only, --missing=print veya
         --missing=print-info gerektiriyor"

    3. "Run 'git remote set-head %s %s' to follow the change, or modify\\neither
       of the 'remote.%s.followRemoteHEAD' or
       'fetch.followRemoteHEAD'\\nconfiguration variables to handle the
       situation differently.\\n\\nUsing this specific setting\\n\\n    git
       config set remote.%s.followRemoteHEAD warn-if-not-%s\\n\\nwill suppress
       the warning until the remote changes HEAD to something else."
       - score: 1
       - description: Semantic error in the last sentence: 'until the remote
         changes HEAD to something else' is rendered as 'uzak konum HEAD'e veya
         başka bir şeye değişene kadar' ('until the remote changes to HEAD or to
         something else'). The source means the remote moves its HEAD to a
         different target; 'HEAD'e' (to HEAD) plus the spurious 'veya' (or)
         garbles the condition. Correct: 'uzak konum HEAD'ini başka bir şeye
         değiştirene kadar'.
       - suggest-msgstr: "Değişikliği izlemek için \\\"git remote set-head %s
         %s\\\" yapın veya\\ndurumu farklı bir şekilde ele almak için
         \\\"remote.%s.followRemoteHEAD\\\"\\nveya fetch.followRemoteHEAD
         yapılandırma değişkenlerinin birinde\\ndeğişiklik yapın.\\n\\n    git
         config set remote.%s.followRemoteHEAD warn-if-not-%s\\n\\nayarını
         kullanmak, uzak konum HEAD'ini başka bir şeye değiştirene\\nkadar
         uyarıyı susturacaktır."

    4. "There are too many unreachable loose objects; run 'git prune' to remove
       them."
       - score: 1
       - description: Semantic reversal + terminology: 'unreachable' is
         translated as 'ulaşılabilir' (reachable) instead of 'ulaşılamayan'; the
         sibling message 'pack unreachable loose objects' is correctly rendered
         'ulaşılamayan gevşek nesneleri paketle'. Also 'loose objects' is
         rendered 'boşta nesne' (unique coinage) while the file convention is
         'gevşek nesne' (9 occurrences). The reachable/unreachable slip predates
         this changeset (only quote style changed here), but since the entry was
         touched it should be fixed now.
       - suggest-msgstr: "Çok fazla ulaşılamayan gevşek nesne var; kaldırmak için
         \\\"git prune\\\" kullanın."

    5. "add to index only; do not add content to object database"
       - score: 1
       - description: Case-suffix error: 'içeriğe' (dative, 'to the content')
         should be 'içeriği' (accusative, 'the content'). As written, 'içeriğe
         nesne veri tabanına ekleme' has two dative complements and no object,
         garbling 'do not add content to the object database'.
       - suggest-msgstr: "yalnızca indekse ekle; içeriği nesne veri tabanına
         ekleme"

    6. "could not check apply state"
       - score: 1
       - description: Word-order error: the compound 'durum uygulaması' means
         'state application' (application of the state), reversing 'apply state'
         (the state of the apply machinery), which should be 'uygulama durumu'.
         As written the error message is confusing to a Turkish reader.
       - suggest-msgstr: "uygulama durumu denetlenemedi"

    7. "could not initialize apply state"
       - score: 1
       - description: Word-order error (same as 'could not check apply state'):
         'durum uygulaması' reverses the compound 'apply state'; should be
         'uygulama durumu'.
       - suggest-msgstr: "uygulama durumu ilklendirilemedi"

    8. "destination exists in the index"
       - score: 1
       - description: Extraneous word garbles the message: 'hedef, konum indekste
         var' (destination, location exists in the index). The source
         'destination exists in the index' (builtin/mv.c) contains no 'location';
         'konum' must be dropped, giving 'hedef, indekste var', matching the
         phrasing of the sibling messages ('hedef, bir dizin değil').
       - suggest-msgstr: "hedef, indekste var"

    9. "too many remotes accepted with name like '%s-X', ignoring this remote"
       - score: 1
       - description: Wrong object ignored: 'ignoring this remote'
         (promisor-remote.c) is translated as 'istek yok sayılıyor' (the request
         is ignored), but the source ignores the remote, not a request. All
         sibling messages in the same source file ('couldn't generate a valid
         remote name...', 'couldn't normalize advertised url...', 'generated
         remote name ... is invalid...') correctly use 'bu uzak konum yok
         sayılıyor'.
       - suggest-msgstr: "\\\"%s-X\\\" adına benzer pek çok uzak konum kabul
         edildi, bu uzak konum yok sayılıyor"

    10. "If you meant to check out a remote tracking branch on <remote>,\\nyou
          can do so by fully qualifying the name with the --track option:\\n\\n
          git %s --track <remote>/%s\\n\\nIf you'd like to always have checkouts
          of an ambiguous name prefer\\none remote, e.g. the 'origin' remote,
          consider setting\\ncheckout.defaultRemote=origin in your config."
        - score: 2
        - description: Terminology: 'remote tracking branch' is rendered 'izleme
          dalı' (tracking branch), dropping 'uzak'; the glossary term is 'uzak
          izleme dalı' (used 10 times elsewhere, incl. the sibling worktree
          message in this batch). Secondary: 'fully qualifying the name' is
          loosely rendered as 'ada --track seçeneğini ekleyerek' (adding --track
          to the name), losing the 'fully qualify' nuance, though the instruction
          stays clear.
        - suggest-msgstr: "<uzak-konum> üzerindeki bir uzak izleme dalını çıkış
          yapmak istediyseniz\\nbunu, ada --track seçeneğini ekleyerek
          yapabilirsiniz:\\n\\n    git %s --track <uzak-konum>/%s\\n\\nBelirsiz
          bir adın her zaman tek bir uzak konuma çıkış yapmasını\\nistiyorsanız;
          örneğin, \\\"origin\\\" uzak konumu,
          yapılandırmanızda\\ncheckout.defaultRemote=origin ayarını yapmayı
          düşünün."

    11. "If you meant to create a worktree from a remote tracking branch
          on\\n<remote>, you can do so by:\\n\\n    git worktree add -b %s %s
          <remote>/%s\\n\\nIf you'd like to always prefer some remote, e.g.
          'origin',\\nconsider setting checkout.defaultRemote=origin in your
          config."
        - score: 2
        - description: Typo: 'yopılandırmanızda' should be 'yapılandırmanızda'
          (transposed vowel). The parallel advice text in the sibling checkout
          message spells it correctly.
        - suggest-msgstr: "<uzak-konum> üzerindeki bir uzak izleme dalından bir
          çalışma\\nağacı oluşturmak istediyseniz bunu şu komutu
          kullanarak\\nyapabilirsiniz:\\n\\n    git worktree add -b %s %s
          <uzak-konum>/%s\\n\\nHer zaman belirli bir uzak konumu tercih
          ediyorsanız; örneğin,\\n\\\"origin\\\", yapılandırmanızda
          checkout.defaultRemote=origin\\nayarını yapmayı düşünün."

    12. "Would delete branch %s (was %s).\\n"
        - score: 2
        - description: Style/consistency with sibling: 'Deleted branch %s (was
          %s).' is translated '%s dalı silindi (%s idi).' (passive). The dry-run
          counterpart should parallel it as '%s dalı silinecek (%s idi).'; the
          current active form 'dalını silecektir' (it will delete the branch)
          with the assertive '-tir' reads unnaturally for a hypothetical outcome.
        - suggest-msgstr: "%s dalı silinecek (%s idi).\\n"

    13. "Would delete remote-tracking branch %s (was %s).\\n"
        - score: 2
        - description: Style/consistency with sibling (same as 'Would delete
          branch'): should be '%s uzak izleme dalı silinecek (%s idi).' to
          parallel the passive form of 'Deleted branch %s (was %s).'. Terminology
          'uzak izleme dalı' itself is correct.
        - suggest-msgstr: "%s uzak izleme dalı silinecek (%s idi).\\n"

    14. "You are in the middle of an am session -- cannot amend."
        - score: 2
        - description: Terminology consistency: 'session' is rendered 'seans',
          but the file's established term is 'oturum': the previous translation
          of 'You are in the middle of an am session.' used 'oturum', and the new
          'cannot do a partial commit during an am session.' in this same
          changeset also uses 'oturum'. 'oturum' is the standard Turkish
          computing term.
        - suggest-msgstr: "Bir \\\"am\\\" oturumunun tam ortasındasınız --
          değiştirme yapılamıyor."

    15. "You are in the middle of an am session."
        - score: 2
        - description: Terminology regression: the previous translation of this
          exact message was "Bir 'am' oturumunun tam ortasındasınız."; the
          re-translation switches to 'seans', which is non-standard for computing
          contexts and inconsistent with the established 'oturum' (see the
          am-session family).
        - suggest-msgstr: "Bir \\\"am\\\" oturumunun tam ortasındasınız."

    16. "cannot delete branch '%s' used by worktree at '%s' for bisect"
        - score: 2
        - description: Terminology consistency: 'bisect' is rendered 'ikiye
          ayırma', a one-off coinage unique in the file; the established
          translation is 'ikili arama' (14 occurrences, e.g. 'You are currently
          bisecting.', 'We cannot bisect more!').
        - suggest-msgstr: "\\\"%s\\\" dalı, ikili arama için \\\"%s\\\" çalışma
          ağacı tarafından kullanıldığından silinemiyor"

    17. "cannot do a partial commit during a cherry-pick."
        - score: 2
        - description: Punctuation/case: the source ends with a period, and the
          file style for such error messages is a capitalized Turkish sentence
          ending with a period (cf. the 'cannot amend' family in this changeset).
          The translation starts lowercase and drops the final period. The
          previous translation of this exact message was 'Bir seç-al sırasında
          kısmi işleme yapılamaz.'; the re-translation lost the capital 'Bir' and
          the period.
        - suggest-msgstr: "Bir seç-al sırasında kısmi işleme yapılamaz."

    18. "cannot do a partial commit during a merge."
        - score: 2
        - description: Punctuation/case: the source ends with a period, and the
          file style for such error messages is a capitalized Turkish sentence
          ending with a period (cf. the 'cannot amend' family in this changeset).
          The translation starts lowercase and drops the final period. The
          previous translation of this exact message was 'Bir birleştirme
          sırasında kısmi işleme yapılamaz.'; the re-translation lost the capital
          'Bir' and the period.
        - suggest-msgstr: "Bir birleştirme sırasında kısmi işleme yapılamaz."

    19. "cannot do a partial commit during a revert."
        - score: 2
        - description: Punctuation/case: the source ends with a period, and the
          file style for such error messages is a capitalized Turkish sentence
          ending with a period (cf. the 'cannot amend' family in this changeset).
          The translation starts lowercase and drops the final period.
        - suggest-msgstr: "Bir geri alma sırasında kısmi işleme yapılamaz."

    20. "cannot do a partial commit during an am session."
        - score: 2
        - description: Punctuation/case: the source ends with a period, and the
          file style for such error messages is a capitalized Turkish sentence
          ending with a period (cf. the 'cannot amend' family in this changeset).
          The translation starts lowercase and drops the final period. The term
          'oturum' itself is correct here; only capitalization and the final
          period are missing.
        - suggest-msgstr: "Bir \\\"am\\\" oturumu sırasında kısmi işleme
          yapılamaz."

    21. "cannot do a partial commit while resolving conflicts during a rebase."
        - score: 2
        - description: Punctuation/case: the source ends with a period, and the
          file style for such error messages is a capitalized Turkish sentence
          ending with a period (cf. the 'cannot amend' family in this changeset).
          The translation starts lowercase and drops the final period.
        - suggest-msgstr: "Bir yeniden temellendirme sırasında çakışmaları
          çözerken kısmi işleme yapılamaz."

    22. "cannot switch branch in the middle of an am session\\nConsider \\\"git
          am --quit\\\" or \\\"git worktree add\\\"."
        - score: 2
        - description: Terminology consistency: 'seans' should be 'oturum' as in
          the am-session family; notably the pre-existing translation of the
          first line of this very message used 'oturum' ("Bir \"am\" oturumunun
          ortasında dal değiştirilemiyor.\n").
        - suggest-msgstr: "Bir \\\"am\\\" oturumunun ortasında dal
          değiştirilemiyor.\\n\\\"git am --quit\\\" veya \\\"git worktree add\\\"
          yapmayı düşünün."

    23. "git bisect start [--term-(bad|new)=<term-new>
          --term-(good|old)=<term-old>]\\n                 [--no-checkout]
          [--first-parent] [--reset-when-found[=<where>]] [<bad> [<good>...]]
          [--] [<pathspec>...]"
        - score: 2
        - description: Truncated placeholder spelling in the usage synopsis:
          '<yeni-trm>' and '<eski-trm>' should be '<yeni-terim>' and
          '<eski-terim>' ('terim' = term), as in the sibling bisect usage lines
          'git bisect (bad|new|<yeni-terim>)' and 'git bisect
          (good|old|<eski-terim>)'. Display-only, but visibly inconsistent within
          the same command's help.
        - suggest-msgstr: "git bisect start [--term-(bad|new)=<yeni-terim>
          --term-(good|old)=<eski-terim>]\\n                 [--no-checkout]
          [--first-parent] [--reset-when-found[=<yer>]] [<hasarlı> [<düzgün>...]]
          [--] [<yol-belirteci>...]"

    24. "how to handle descendants that become empty"
        - score: 2
        - description: Orthographic inconsistency for 'descendants': rendered
          here as two words 'alt soy', while the file's other occurrence ('failed
          replaying descendants' -> 'altsoy yeniden oynatılamadı') and the
          glossary's compound style (e.g. 'upstream' -> 'üstkaynak') use the
          single compound 'altsoy'.
        - suggest-msgstr: "boşalan altsoyun nasıl ele alınacağı"

    25. "unable to get common directory"
        - score: 2
        - description: Terminology: 'common directory' (git's shared
          GIT_COMMON_DIR concept, setup.c get_common_dir()) is rendered 'ortak
          çalışma dizini' (common WORKING directory), inserting 'çalışma' which
          is absent from the source and names a different git concept ('working
          directory' = 'çalışma dizini'). Should be 'ortak dizin alınamıyor'.
        - suggest-msgstr: "ortak dizin alınamıyor"

For full review details, see the report JSON file

