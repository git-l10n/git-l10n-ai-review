🔍 Review Report

  - Review file: po/ga.po
  - Review range: git-po/master..HEAD
  - Base commit: 566b6997dd47 (git-po/master)
  - Head commit: 0b44b86edff5 (HEAD)
  - Commits: 1
    - 4b3d18906170 l10n: ga.po: update for Git 2.98

  - Review score: 80/100
  - Total entries: 116
  - Perfect (no issue): 75
  - With issues: 41

  - Critical (P0): 7
  - Major (P1): 14
  - Minor (P2): 20

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. "squash" was translated as "a bhrú" (to push). Source: "cannot squash %s
     (%s) that does not target base commit without '--edit'". Translation: "ní
     féidir %s (%s) nach spriocdhíríonn ar an mbun-thiomantas a bhrú gan
     '--edit'". "a bhrú" is the established translation of "push", so the
     message says the commit cannot be pushed. Other new strings translate
     "squash" as "cur le chéile" or "comhdhlúthú", and older strings keep
     "squash".
     - `severity: P0`
     - `msgid: "cannot squash %s (%s) that does not target base commit without '--edit'"`
     - `msgstr: "ní féidir %s (%s) nach spriocdhíríonn ar an mbun-thiomantas a bhrú gan '--edit'"`
     - `suggest_msgstr: "ní féidir squash a dhéanamh ar %s (%s) nach bhfuil dírithe ar an mbun-thiomantas gan '--edit'"`

  2. "resolution" (a remembered conflict resolution) was translated as "rún",
     which means "secret" or "intention". Neighbouring messages use "réiteach":
     source "Recorded resolution for '%s'.", translation "Réiteach taifeadta le
     haghaidh '%s'.". Source: "could not copy resolution for '%s'".
     Translation: "níorbh fhéidir rún a chóipeáil do '%s'".
     - `severity: P0`
     - `msgid: "could not copy resolution for '%s'"`
     - `msgstr: "níorbh fhéidir rún a chóipeáil do '%s'"`
     - `suggest_msgstr: "níorbh fhéidir an réiteach a chóipeáil le haghaidh '%s'"`

  3. "squash" was translated as "brúite" (pushed/pressed). In this file "brú"
     is the word for "push" ("push all branches" is "brúigh gach brainse"), and
     existing squash text keeps the English term ("nothing to squash" is "rud
     ar bith le squash"). Source: "could not prepare the squash message".
     Translation: "níorbh fhéidir an teachtaireacht brúite a ullmhú".
     - `severity: P0`
     - `msgid: "could not prepare the squash message"`
     - `msgstr: "níorbh fhéidir an teachtaireacht brúite a ullmhú"`
     - `suggest_msgstr: "níorbh fhéidir an teachtaireacht squash a ullmhú"`

  4. The translated usage line is the synopsis of "git history fixup", not "git
     history reword". Source: "git history reword <commit> [--dry-run]
     [--update-refs=(branches|head)] [--[no-]gpg-sign[=<key-id>]]".
     Translation: "git history fixup <commit> [--dry-run]
     [--update-refs=(branches|head)] [--reedit-message]
     [--empty=(drop|keep|abort)] [--[no-]gpg-sign[=<key-id>]]". The subcommand
     is wrong, and the translation adds --reedit-message and --empty=, which
     are not part of reword. In this file, "git history drop" and "git history
     fixup" keep their own synopsis.
     - `severity: P0`
     - `msgid: "git history reword <commit> [--dry-run] [--update-refs=(branches|head)] [--[no-]gpg-sign[=<key-id>]]"`
     - `msgstr: "git history fixup <commit> [--dry-run] [--update-refs=(branches|head)] [--reedit-message] [--empty=(drop|keep|abort)] [--[no-]gpg-sign[=<key-id>]]"`
     - `suggest_msgstr: "git history reword <commit> [--dry-run] [--update-refs=(branches|head)] [--[no-]gpg-sign[=<key-id>]]"`

  5. The translated usage line is the synopsis of "git history fixup", not "git
     history split". Source: "git history split <commit> [--dry-run]
     [--update-refs=(branches|head)] [--[no-]gpg-sign[=<key-id>]] [--]
     [<pathspec>...]". Translation: "git history fixup <commit> [--dry-run]
     [--update-refs=(branches|head)] [--reedit-message]
     [--empty=(drop|keep|abort)] [--[no-]gpg-sign[=<key-id>]]". The subcommand
     is wrong, fixup-only options were added, and "[--] [<pathspec>...]" was
     dropped.
     - `severity: P0`
     - `msgid: "git history split <commit> [--dry-run] [--update-refs=(branches|head)] [--[no-]gpg-sign[=<key-id>]] [--] [<pathspec>...]"`
     - `msgstr: "git history fixup <commit> [--dry-run] [--update-refs=(branches|head)] [--reedit-message] [--empty=(drop|keep|abort)] [--[no-]gpg-sign[=<key-id>]]"`
     - `suggest_msgstr: "git history split <commit> [--dry-run] [--update-refs=(branches|head)] [--[no-]gpg-sign[=<key-id>]] [--] [<pathspec>...]"`

  6. The translated usage line is the synopsis of "git history fixup", not "git
     history squash". Source: "git history squash [--dry-run]
     [--update-refs=(branches|head)] [--[no-]edit] [--[no-]gpg-sign[=<key-id>]]
     <revision-range>". Translation: "git history fixup <commit> [--dry-run]
     [--update-refs=(branches|head)] [--reedit-message]
     [--empty=(drop|keep|abort)] [--[no-]gpg-sign[=<key-id>]]". The subcommand,
     the argument (<revision-range>, not <commit>), and the options
     (--[no-]edit versus --reedit-message and --empty=) are all different.
     - `severity: P0`
     - `msgid: "git history squash [--dry-run] [--update-refs=(branches|head)] [--[no-]edit] [--[no-]gpg-sign[=<key-id>]] <revision-range>"`
     - `msgstr: "git history fixup <commit> [--dry-run] [--update-refs=(branches|head)] [--reedit-message] [--empty=(drop|keep|abort)] [--[no-]gpg-sign[=<key-id>]]"`
     - `suggest_msgstr: "git history squash [--dry-run] [--update-refs=(branches|head)] [--[no-]edit] [--[no-]gpg-sign[=<key-id>]] <revision-range>"`

  7. The technical name "ignore-revs" was replaced by
     "neamhaird-luath-athraithe", which does not mean ignore-revs, and "blob"
     became "bhloba". The parallel new string keeps the name: source "ignoring
     overly large ignore-revs file '%s'", translation "ag neamhaird de chomhad
     'ignore-revs' atá ró-mhór '%s'". The one-word entry translates "blob" as
     "blob". Source: "ignoring overly large ignore-revs blob '%s'".
     Translation: "ag déanamh neamhaird ar bhloba ró-mhór
     neamhaird-luath-athraithe '%s'".
     - `severity: P0`
     - `msgid: "ignoring overly large ignore-revs blob '%s'"`
     - `msgstr: "ag déanamh neamhaird ar bhloba ró-mhór neamhaird-luath-athraithe '%s'"`
     - `suggest_msgstr: "ag neamhaird de bhlob 'ignore-revs' atá ró-mhór '%s'"`

  8. The Irish negation is attached in English word order, so the sentence does
     not say "is not absolute". Source: "%s '%s' not absolute". Translation:
     "%s '%s' ní absalóideach". "absalóideach" itself is a suitable word for
     "absolute".
     - `severity: P1`
     - `msgid: "%s '%s' not absolute"`
     - `msgstr: "%s '%s' ní absalóideach"`
     - `suggest_msgstr: "níl %s '%s' absalóideach"`

  9. "ongoing" applies only to "cumasc" (merge). "cherry-pick" is "rogha
     silíní" ("cherry choice"); the established term is "pioc silíní" (msgid
     "cherry-pick"). The pronoun "sé" does not belong with the option name as
     the subject. Source: "--merge requires an ongoing merge, cherry-pick,
     revert or rebase". Translation: "--merge éilíonn sé cumasc leanúnach,
     rogha silíní, aisiompú nó athbhunú". "aisiompú" (revert) and "athbhunú"
     (rebase) match other strings.
     - `severity: P1`
     - `msgid: "--merge requires an ongoing merge, cherry-pick, revert or rebase"`
     - `msgstr: "--merge éilíonn sé cumasc leanúnach, rogha silíní, aisiompú nó athbhunú"`
     - `suggest_msgstr: "Éilíonn --merge go bhfuil cumasc, pioc silíní, aisiompú nó athbhunú ar siúl"`

  10. The help text does not say that rewritten commits are signed with GPG.
      "GPG-sign" is left untranslated in verb position, plural "commits" became
      singular "Tiomantas", and the word order reads as a rewritten GPG-sign
      commit. Elsewhere "sign" is "síniú" (source "GPG sign the push",
      translation "Síníonn GPG an brú") and "commit" is "tiomantas" (plural
      "tiomantais"). Source: "GPG-sign rewritten commits". Translation:
      "Tiomantas athscríofa GPG-sign".
      - `severity: P1`
      - `msgid: "GPG-sign rewritten commits"`
      - `msgstr: "Tiomantas athscríofa GPG-sign"`
      - `suggest_msgstr: "Sínigh na tiomantais athscríofa le GPG"`

  11. This is a progress label, parallel to source "Writing references",
      translation "Tagairtí a scríobh". "Tagairtí léitheoireachta" means
      "references of reading" ("léitheoireacht" is the activity of reading),
      not "Reading references". Source: "Reading references". Translation:
      "Tagairtí léitheoireachta".
      - `severity: P1`
      - `msgid: "Reading references"`
      - `msgstr: "Tagairtí léitheoireachta"`
      - `suggest_msgstr: "Tagairtí a léamh"`

  12. "object" was translated as "oibiacht" (objectivity) instead of "réad",
      which is the file's term ("unknown object storage format '%s'" is
      "formáid stórála réad anaithnid '%s'"). Source: "cannot perform local
      clone with non-default object storage format". Translation: "ní féidir
      clón áitiúil a dhéanamh le formáid stórála oibiacht nach í an fhormáid
      réamhshocraithe í".
      - `severity: P1`
      - `msgid: "cannot perform local clone with non-default object storage format"`
      - `msgstr: "ní féidir clón áitiúil a dhéanamh le formáid stórála oibiacht nach í an fhormáid réamhshocraithe í"`
      - `suggest_msgstr: "ní féidir clón áitiúil a dhéanamh le formáid stórála réad nach í an fhormáid réamhshocraithe í"`

  13. "commit" here is a verb meaning to finalize the object transaction.
      "tiomantas" is a noun, and it is this file's word for a git commit, so
      the message reads as a failed commit object. The sibling string uses a
      verbal noun: source "failed to finalize object transaction", translation
      "theip ar idirbheart réada a thabhairt chun críche". Source: "failed to
      commit object transaction". Translation: "theip ar thiomantas idirbhirt
      réada".
      - `severity: P1`
      - `msgid: "failed to commit object transaction"`
      - `msgstr: "theip ar thiomantas idirbhirt réada"`
      - `suggest_msgstr: "theip ar an idirbheart réada a thiomnú"`

  14. "object" was translated as "oibiacht" (objectivity) instead of "réad".
      Source: "falling back to non-local clone because of non-default object
      storage format". Translation: "ag dul ar ais chuig clónáil neamh-áitiúil
      mar gheall ar fhormáid stórála oibiacht nach í an fhormáid
      réamhshocraithe í". The rest (falling back to a non-local clone) is
      accurate.
      - `severity: P1`
      - `msgid: "falling back to non-local clone because of non-default object storage format"`
      - `msgstr: "ag dul ar ais chuig clónáil neamh-áitiúil mar gheall ar fhormáid stórála oibiacht nach í an fhormáid réamhshocraithe í"`
      - `suggest_msgstr: "ag dul ar ais chuig clónáil neamh-áitiúil mar gheall ar fhormáid stórála réad nach í an fhormáid réamhshocraithe í"`

  15. "ní raibh ann do" is past tense ("there was not") rather than "is not a".
      "raon leasaithe" means "range of an amendment"; the same English term is
      "raon athbhreithnithe" in other new strings, and "revision" is
      "athbhreithniú" in this file, while "leasú" is used for "amend". Source:
      "not a '<base>..<tip>' revision range". Translation: "ní raibh ann do
      raon leasaithe '<base>..<tip>'". The placeholders <base> and <tip> are
      correctly left untranslated.
      - `severity: P1`
      - `msgid: "not a '<base>..<tip>' revision range"`
      - `msgstr: "ní raibh ann do raon leasaithe '<base>..<tip>'"`
      - `suggest_msgstr: "ní raon athbhreithnithe '<base>..<tip>' é"`

  16. "sáraithe" (overridden) modifies "nótaí" (the notes), so this says the
      notes were overridden rather than that notes behavior is overridden. The
      line is also a noun phrase, not the action "override". "range diff" is
      the range-diff feature; other entries keep "range-diff", and "raon
      difríochta" means "range of difference". Source: "override notes behavior
      for the range diff". Translation: "iompar nótaí sáraithe don raon
      difríochta".
      - `severity: P1`
      - `msgid: "override notes behavior for the range diff"`
      - `msgstr: "iompar nótaí sáraithe don raon difríochta"`
      - `suggest_msgstr: "sáraigh iompar na nótaí don range-diff"`

  17. "object" was translated as "oibiachta" (from "oibiacht", objectivity)
      instead of "réad" (msgid "object" is "réad"). Source: "show the object
      format used by the remote repository". Translation: "taispeáin an
      fhormáid oibiachta a úsáideann an stór cianda".
      - `severity: P1`
      - `msgid: "show the object format used by the remote repository"`
      - `msgstr: "taispeáin an fhormáid oibiachta a úsáideann an stór cianda"`
      - `suggest_msgstr: "taispeáin an fhormáid réada a úsáideann an stóras cianda"`

  18. "object" was translated as "oibiacht" (objectivity), not "réad". msgid
      "object" is "réad", and the related string "unknown object storage format
      '%s'" is "formáid stórála réad anaithnid '%s'". Source: "specify the
      object storage format to use". Translation: "sonraigh an fhormáid stórála
      oibiacht a úsáidfear".
      - `severity: P1`
      - `msgid: "specify the object storage format to use"`
      - `msgstr: "sonraigh an fhormáid stórála oibiacht a úsáidfear"`
      - `suggest_msgstr: "sonraigh an fhormáid stórála réad a úsáidfear"`

  19. "tiomantas ceann amháin" does not mean "one tip commit": the word order
      is wrong, and "ceann" means "head" or "one" rather than "tip". Source:
      "the revision range contains more than one tip commit". Translation: "tá
      níos mó ná tiomantas ceann amháin sa raon athbhreithnithe". "raon
      athbhreithnithe" for "revision range" matches the file's term
      "athbhreithniú".
      - `severity: P1`
      - `msgid: "the revision range contains more than one tip commit"`
      - `msgstr: "tá níos mó ná tiomantas ceann amháin sa raon athbhreithnithe"`
      - `suggest_msgstr: "tá níos mó ná aon tiomantas bairr amháin sa raon athbhreithnithe"`

  20. After "ní féidir ... a" a verbal noun is required. "tiomantas" is a noun
      (a commit), so "a thiomantas" is not grammatical; the verb is "a
      thiomnú". "roghanna malartacha" means "alternative choices", whereas
      "unable to read alternates file" uses "comhad malartach" for the same
      alternates file. Source: "unable to commit alternates file". Translation:
      "ní féidir comhad na roghanna malartacha a thiomantas".
      - `severity: P1`
      - `msgid: "unable to commit alternates file"`
      - `msgstr: "ní féidir comhad na roghanna malartacha a thiomantas"`
      - `suggest_msgstr: "ní féidir an comhad malartach a thiomnú"`

  21. "using 'full'" was translated as "á úsáid 'full'". "á úsáid" means "using
      it" / "being used" and does not take 'full' as its object, so the
      fallback value is not clearly "using 'full'". Source: "unknown
      transfer.connectivityCheck algorithm '%s', using 'full'". Translation:
      "algartam transfer.connectivityCheck anaithnid '%s', á úsáid 'full'".
      "algartam ... anaithnid" is a correct rendering of "unknown algorithm",
      and the config key is correctly left untranslated.
      - `severity: P1`
      - `msgid: "unknown transfer.connectivityCheck algorithm '%s', using 'full'"`
      - `msgstr: "algartam transfer.connectivityCheck anaithnid '%s', á úsáid 'full'"`
      - `suggest_msgstr: "algartam transfer.connectivityCheck anaithnid '%s', ag úsáid 'full'"`

  22. "payload" was translated as "ualach" (a load or burden). The sibling
      reference-storage message uses "ualach sonraí" (a data load) for the same
      English word, which is distinct from "format". Source: "attempt to
      reinitialize repository with different object storage payload".
      Translation: "déan iarracht an stór a aththionscnamh le hualach stórála
      réad éagsúil". "réad" for "object" and "aththionscnamh" for
      "reinitialize" are appropriate.
      - `severity: P2`
      - `msgid: "attempt to reinitialize repository with different object storage payload"`
      - `msgstr: "déan iarracht an stór a aththionscnamh le hualach stórála réad éagsúil"`
      - `suggest_msgstr: "déan iarracht an stór a aththionscnamh le payload stórála réad éagsúil"`

  23. "payload" is "ualach sonraí" (data load) here and "ualach" (load) in
      "attempt to reinitialize repository with different object storage
      payload". Source: "attempt to reinitialize repository with different
      reference storage payload". Translation: "déan iarracht an stór a
      aththionscnamh le hualach sonraí stórála tagartha difriúil". Keep the
      technical term "payload" in both messages.
      - `severity: P2`
      - `msgid: "attempt to reinitialize repository with different reference storage payload"`
      - `msgstr: "déan iarracht an stór a aththionscnamh le hualach sonraí stórála tagartha difriúil"`
      - `suggest_msgstr: "déan iarracht an stór a aththionscnamh le payload stórála tagartha éagsúil"`

  24. A space splits the prefix from the identifier: "droch- pack-int-id". The
      older message keeps the English label: source "bad pack-int-id: %u (%u
      total packs)", translation "bad pack-int-id: %u (pacáistí iomlána %u)".
      Source: "bad pack-int-id: %<PRIu32> (%<PRIu32> total packs)".
      Translation: "droch- pack-int-id: %<PRIu32> (%<PRIu32> pacáistí san
      iomlán)". The placeholders are intact.
      - `severity: P2`
      - `msgid: "bad pack-int-id: %<PRIu32> (%<PRIu32> total packs)"`
      - `msgstr: "droch- pack-int-id: %<PRIu32> (%<PRIu32> pacáistí san iomlán)"`
      - `suggest_msgstr: "pack-int-id neamhbhailí: %<PRIu32> (%<PRIu32> pacáistí san iomlán)"`

  25. "squash" / "being squashed" were paraphrased as "cur le chéile" (put
      together). That is understandable, but this batch also uses "brú" (push),
      "comhdhlúthú" (consolidate), and "comhcheangailte" (combined) for squash,
      while older strings keep the English word ("nothing to squash" is "rud ar
      bith le squash"). Source: "cannot squash %s (%s): its target is not being
      squashed". Translation: "ní féidir %s (%s) a chur le chéile: níl a sprioc
      á cur le chéile".
      - `severity: P2`
      - `msgid: "cannot squash %s (%s): its target is not being squashed"`
      - `msgstr: "ní féidir %s (%s) a chur le chéile: níl a sprioc á cur le chéile"`
      - `suggest_msgstr: "ní féidir squash a dhéanamh ar %s (%s): níl squash á dhéanamh ar a sprioc"`

  26. "squash" was translated as "comhdhlúthú" (consolidate). The meaning is
      close, but it does not match older strings that keep "squash", nor the
      other new paraphrases "cur le chéile", "comhcheangailte", and "brú".
      Source: "cannot squash down to root commit". Translation: "ní féidir
      comhdhlúthú síos go dtí an tiomantas fréimhe". "tiomantas fréimhe" is a
      good rendering of "root commit".
      - `severity: P2`
      - `msgid: "cannot squash down to root commit"`
      - `msgstr: "ní féidir comhdhlúthú síos go dtí an tiomantas fréimhe"`
      - `suggest_msgstr: "ní féidir squash a dhéanamh síos go dtí an tiomantas fréimhe"`

  27. "revision range" is "raon leasuithe" (amendment range). The same English
      term is "raon athbhreithnithe" in other new history messages, and
      "revision" is "athbhreithniú" in this file. "tá ... ag teastáil ón ordú"
      is a good rendering of "expects". Source: "command expects a revision
      range". Translation: "tá raon leasuithe ag teastáil ón ordú".
      - `severity: P2`
      - `msgid: "command expects a revision range"`
      - `msgstr: "tá raon leasuithe ag teastáil ón ordú"`
      - `suggest_msgstr: "tá raon athbhreithnithe ag teastáil ón ordú"`

  28. "squashed" was translated as "comhcheangailte" (combined/merged). Source:
      "failed writing squashed commit". Translation: "theip ar scríobh an
      tiomantais chomhcheangailte". Use "squash", as in the existing "nothing
      to squash" → "rud ar bith le squash", so it is not confused with a merge
      or with the other paraphrases in this batch.
      - `severity: P2`
      - `msgid: "failed writing squashed commit"`
      - `msgstr: "theip ar scríobh an tiomantais chomhcheangailte"`
      - `suggest_msgstr: "theip ar an tiomantas squash a scríobh"`

  29. Two of the three <format> placeholders were translated to <formáid>, but
      --ref-storage-format still says <format>. Source has
      "[--object-format=<format>] [--ref-storage-format=<format>]
      [--object-storage-format=<format>]". Translation has
      "[--object-format=<formáid>] [--ref-storage-format=<format>]
      [--object-storage-format=<formáid>]".
      - `severity: P2`
      - `msgid: "git init [-q | --quiet] [--bare] [--template=<template-directory>]\\n         [--separate-git-dir <git-dir>] [--object-format=<format>]\\n         [--ref-storage-format=<format>] [--object-storage-format=<format>]\\n         [-b <branch-name> | --initial-branch=<branch-name>]\\n         [--shared[=<permissions>]] [<directory>]"`
      - `msgstr: "git init [-q | --quiet] [--bare] [--template=<eolaire-teimpléid>]\\n         [--separate-git-dir <eolaire-git>] [--object-format=<formáid>]\\n         [--ref-storage-format=<format>] [--object-storage-format=<formáid>]\\n         [-b <ainm-brainse> | --initial-branch=<ainm-brainse>]\\n         [--shared[=<ceadanna>]] [<eolaire>]"`
      - `suggest_msgstr: "git init [-q | --quiet] [--bare] [--template=<eolaire-teimpléid>]\\n         [--separate-git-dir <eolaire-git>] [--object-format=<formáid>]\\n         [--ref-storage-format=<formáid>] [--object-storage-format=<formáid>]\\n         [-b <ainm-brainse> | --initial-branch=<ainm-brainse>]\\n         [--shared[=<ceadanna>]] [<eolaire>]"`

  30. "path" is "conair" here, but the file's term is "cosán" (msgid "path" is
      "cosán", and the new "path too long" string uses "cosán"). Source: "index
      entry path is too long (%<PRIuMAX> bytes)". Translation: "tá conair
      iontrála an innéacs rófhada (%<PRIuMAX> beart)". The placeholder and
      "beart" for "bytes" are correct.
      - `severity: P2`
      - `msgid: "index entry path is too long (%<PRIuMAX> bytes)"`
      - `msgstr: "tá conair iontrála an innéacs rófhada (%<PRIuMAX> beart)"`
      - `suggest_msgstr: "tá cosán iontrála an innéacs rófhada (%<PRIuMAX> beart)"`

  31. The same verb "advertised" is "thuairiscigh" (reported) here and
      "d'fhógair" in the sibling string. Source of the sibling: "remote
      advertised invalid ref name '%s', ignoring". Translation of the sibling:
      "d’fhógair an taobh iargúlta ainm tagartha neamhbhailí '%s'; á
      neamhaird". Source: "remote advertised invalid symref-target '%s',
      ignoring". Translation: "thuairiscigh an taobh iargúlta sprioc-thagairt
      shiombalach neamhbhailí '%s'; á neamhaird". "sprioc-thagairt shiombalach"
      is a fair rendering of "symref-target".
      - `severity: P2`
      - `msgid: "remote advertised invalid symref-target '%s', ignoring"`
      - `msgstr: "thuairiscigh an taobh iargúlta sprioc-thagairt shiombalach neamhbhailí '%s'; á neamhaird"`
      - `suggest_msgstr: "d'fhógair an taobh iargúlta sprioc-thagairt shiombalach neamhbhailí '%s'; á neamhaird"`

  32. "squashing" was translated as "cuirfí ... le chéile" (would be put
      together), and "using '--edit'" became "agus úsáid '--edit'" ("and use
      '--edit'"). "chaillfí a theachtaireacht" correctly says the message would
      be lost. Source: "squashing %s (%s) would discard its message, please
      combine them using '--edit'". Translation: "dá gcuirfí %s (%s) le chéile,
      chaillfí a theachtaireacht; cuir le chéile iad agus úsáid '--edit' le do
      thoil".
      - `severity: P2`
      - `msgid: "squashing %s (%s) would discard its message, please combine them using '--edit'"`
      - `msgstr: "dá gcuirfí %s (%s) le chéile, chaillfí a theachtaireacht; cuir le chéile iad agus úsáid '--edit' le do thoil"`
      - `suggest_msgstr: "dá ndéanfaí squash ar %s (%s), chaillfí a theachtaireacht; comhcheanglaigh iad trí '--edit' a úsáid"`

  33. "squashing" is "comhdhlúthú" here and "cur le chéile" in the sibling
      string about discarding the message. The 'squash!' marker and "using
      '--edit'" ("trí úsáid a bhaint as '--edit'") are rendered correctly, and
      "scríobhfar thar" correctly means "would overwrite". Source: "squashing
      %s (%s) would overwrite 'squash!' message, please combine them using
      '--edit'". Translation: "Má dhéantar %s (%s) a chomhdhlúthú, scríobhfar
      thar an teachtaireacht 'squash!'; déan iad a chomhcheangal trí úsáid a
      bhaint as '--edit', le do thoil.".
      - `severity: P2`
      - `msgid: "squashing %s (%s) would overwrite 'squash!' message, please combine them using '--edit'"`
      - `msgstr: "Má dhéantar %s (%s) a chomhdhlúthú, scríobhfar thar an teachtaireacht 'squash!'; déan iad a chomhcheangal trí úsáid a bhaint as '--edit', le do thoil."`
      - `suggest_msgstr: "dá ndéanfaí squash ar %s (%s), scríobhfaí thar an teachtaireacht 'squash!'; comhcheanglaigh iad trí '--edit' a úsáid"`

  34. "squashed commit" was translated as "tiomantas comhcheangailte" (combined
      commit). "mar shliocht" is an acceptable collective for "descendants",
      and the missing space before %s matches the source. Source: "the
      following branches cannot be rewritten as descendants of the squashed
      commit:%s". Translation: "ní féidir na brainsí seo a athscríobh mar
      shliocht den tiomantas comhcheangailte:%s".
      - `severity: P2`
      - `msgid: "the following branches cannot be rewritten as descendants of the squashed commit:%s"`
      - `msgstr: "ní féidir na brainsí seo a athscríobh mar shliocht den tiomantas comhcheangailte:%s"`
      - `suggest_msgstr: "ní féidir na brainsí seo a athscríobh mar shliocht den tiomantas squash:%s"`

  35. "nothing to squash" was translated as "níl aon rud le comhdhlúthú"
      (nothing to consolidate). The existing string "Already up to date.
      (nothing to squash)" is "Cothrom le dáta cheana féin. (rud ar bith le
      squash)". "raon athbhreithnithe" correctly uses the file's word for
      revision. Source: "the revision range holds a single commit; nothing to
      squash". Translation: "Tá tiomantas amháin sa raon athbhreithnithe; níl
      aon rud le comhdhlúthú".
      - `severity: P2`
      - `msgid: "the revision range holds a single commit; nothing to squash"`
      - `msgstr: "Tá tiomantas amháin sa raon athbhreithnithe; níl aon rud le comhdhlúthú"`
      - `suggest_msgstr: "Tá tiomantas amháin sa raon athbhreithnithe; níl aon rud le squash"`

  36. "revision range" is "raon leasuithe" (range of amendments) here, but
      "raon athbhreithnithe" in "the revision range contains more than one tip
      commit" and "the revision range holds a single commit". "leasú" is this
      file's word for "amend", and "revision" is "athbhreithniú". Source: "the
      revision range is empty". Translation: "tá an raon leasuithe folamh".
      - `severity: P2`
      - `msgid: "the revision range is empty"`
      - `msgstr: "tá an raon leasuithe folamh"`
      - `suggest_msgstr: "tá an raon athbhreithnithe folamh"`

  37. "lazy fetches" was translated as "aisghabhálacha leisciúla" (lazy
      recoveries). The related string "lazy fetching disabled; some objects may
      not be available" is "tarraingt leisciúil míchumasaithe; b'fhéidir nach
      mbeidh roinnt rudaí ar fáil", and "could not fetch %s from promisor
      remote" is "ní fhéadfaí %s a fháil ó iargúlta gealltanach". "aisghabháil"
      is also used for "revert"/"retrieve", so it is easy to misread. The
      question "pointing at the repository itself" is accurate. Source: "too
      many nested lazy fetches (%d); is a promisor remote pointing at the
      repository itself?". Translation: "an iomarca aisghabhálacha leisciúla
      neadaithe (%d); an bhfuil cianstóras gealltóra dírithe ar an stóras
      féin?".
      - `severity: P2`
      - `msgid: "too many nested lazy fetches (%d); is a promisor remote pointing at the repository itself?"`
      - `msgstr: "an iomarca aisghabhálacha leisciúla neadaithe (%d); an bhfuil cianstóras gealltóra dírithe ar an stóras féin?"`
      - `suggest_msgstr: "an iomarca tarraingtí leisciúla neadaithe (%d); an bhfuil iargúlta gealltanach dírithe ar an stóras féin?"`

  38. The article "na" changes "loose object index" into "the index of the
      loose objects". The sibling string does not: source "failed to write
      loose object index %s", translation "theip ar innéacs réad scaoilte %s a
      scríobh". Other loose-object messages also use "réad scaoilte" without
      "na" ("corrupt loose object '%s'" is "réad scaoilte truaillithe '%s'").
      Source: "unable to read loose object index %s". Translation: "ní féidir
      innéacs na réad scaoilte %s a léamh".
      - `severity: P2`
      - `msgid: "unable to read loose object index %s"`
      - `msgstr: "ní féidir innéacs na réad scaoilte %s a léamh"`
      - `suggest_msgstr: "ní féidir innéacs réad scaoilte %s a léamh"`

  39. "alternates file" is "comhad na roghanna malartacha" ("the file of the
      alternative choices"). The read string in this update uses "comhad
      malartach": source "unable to read alternates file '%s'", translation "ní
      féidir comhad malartach '%s' a léamh". "roghanna" means "choices" or
      "options", which is not the alternates file. Source: "unable to write
      alternates file". Translation: "ní féidir comhad na roghanna malartacha a
      scríobh".
      - `severity: P2`
      - `msgid: "unable to write alternates file"`
      - `msgstr: "ní féidir comhad na roghanna malartacha a scríobh"`
      - `suggest_msgstr: "ní féidir an comhad malartach a scríobh"`

  40. "specified via %s" is "sonraithe le %s" ("specified with %s"). The
      reference-storage sibling uses "trí" for the same "via": source "unknown
      ref storage format specified via %s: '%s'", translation "formáid stórála
      tagartha anaithnid sonraithe trí %s: '%s'". Source: "unknown object
      storage format specified via %s: '%s'". Translation: "formáid stórála
      réad anaithnid sonraithe le %s: '%s'". "réad" for "object" is correct.
      - `severity: P2`
      - `msgid: "unknown object storage format specified via %s: '%s'"`
      - `msgstr: "formáid stórála réad anaithnid sonraithe le %s: '%s'"`
      - `suggest_msgstr: "formáid stórála réad anaithnid sonraithe trí %s: '%s'"`

  41. "unknown" is the long clause "nach bhfuil ar eolas" ("that is not known")
      instead of "anaithnid", which is used for the same word in "unknown
      object storage format '%s'" → "formáid stórála réad anaithnid '%s'" and
      in "unknown object storage format specified via %s: '%s'". The relative
      clause also sits awkwardly before "sonraithe". Source: "unknown object
      storage format specified via command line: '%s'". Translation: "formáid
      stórála réad nach bhfuil ar eolas sonraithe tríd an líne ordaithe: '%s'".
      "líne ordaithe" is a good rendering of "command line".
      - `severity: P2`
      - `msgid: "unknown object storage format specified via command line: '%s'"`
      - `msgstr: "formáid stórála réad nach bhfuil ar eolas sonraithe tríd an líne ordaithe: '%s'"`
      - `suggest_msgstr: "formáid stórála réad anaithnid sonraithe tríd an líne ordaithe: '%s'"`

