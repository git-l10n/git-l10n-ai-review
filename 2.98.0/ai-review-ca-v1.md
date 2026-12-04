🔍 Review Report

  - Review context: unavailable

  - Review score: 88/100
  - Total entries: 127
  - Perfect (no issue): 101
  - With issues: 26

  - Critical (P0): 5
  - Major (P1): 9
  - Minor (P2): 12

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. Wrong operation: "since the last checkout" is translated as "des de
     l'última baixada". The glossary maps "checkout" to "agafar" and "pull" to
     "baixar", and the rest of this file uses "agafar" for checkout (for
     example "crea i agafa una branca nova"). "Baixada" means a pull, which is
     a different Git operation from the checkout named in the source. The
     following sentence already tells the user to run "git pull".
     - `severity: P0`
     - `msgid: "Updates were rejected because the tip of the remote-tracking branch has\\nbeen updated since the last checkout. If you want to integrate the\\nremote changes, use 'git pull' before pushing again.\\nSee the 'Note about fast-forwards' in 'git push --help' for details."`
     - `msgstr: "Les actualitzacions s'han rebutjat perquè la punta de la branca de seguiment remot\\ns'ha actualitzat des de l'última baixada. Si voleu integrar els\\ncanvis remots, utilitzeu «git pull» abans de tornar a pujar.\\nVegeu «Note about fast-forwards» a «git push --help» per a més detalls."`
     - `suggest_msgstr: "Les actualitzacions s'han rebutjat perquè la punta de la branca de seguiment remot\\ns'ha actualitzat des de l'última vegada que es va agafar. Si voleu integrar els\\ncanvis remots, utilitzeu «git pull» abans de tornar a pujar.\\nVegeu «Note about fast-forwards» a «git push --help» per a més detalls."`

  2. The translation is garbled. Source: "attempt to reinitialize repository
     with different reference storage payload". Translation: "s'ha intentat
     reactivar el repositori de reinicialitzar el dipòsit amb una càrrega útil
     d'emmagatzematge de referències diferent". The span "de reinicialitzar el
     dipòsit" is leftover draft text, and "dipòsit" is not the glossary term
     ("repositori"). "reactivar" should be "reinicialitzar", as in the sibling
     message about a different hash.
     - `severity: P0`
     - `msgid: "attempt to reinitialize repository with different reference storage payload"`
     - `msgstr: "s'ha intentat reactivar el repositori de reinicialitzar el dipòsit amb una càrrega útil d'emmagatzematge de referències diferent"`
     - `suggest_msgstr: "s'ha intentat reinicialitzar el repositori amb una càrrega útil d'emmagatzematge de referències diferent"`

  3. Wrong object. Source: "specify the object storage format to use".
     Translation: "especifiqueu el format d'emmagatzematge de referències a
     usar", which is the reference storage format. It is identical to the
     translation of "specify the reference storage format to use", so the two
     options are no longer distinguished. "object" here is "objectes", as in
     "format d'emmagatzematge d'objectes".
     - `severity: P0`
     - `msgid: "specify the object storage format to use"`
     - `msgstr: "especifiqueu el format d'emmagatzematge de referències a usar"`
     - `suggest_msgstr: "especifiqueu el format d'emmagatzematge d'objectes a usar"`

  4. Wrong verb: "read" is translated as "escriure" ("write"). Source: "unable
     to read loose object index %s". The following message, "unable to write
     '%s'", is the one that means "escriure". This error is reported when
     loose_object_map_read fails.
     - `severity: P0`
     - `msgid: "unable to read loose object index %s"`
     - `msgstr: "no s'ha pogut escriure l'índex d'objectes solts %s"`
     - `suggest_msgstr: "no s'ha pogut llegir l'índex d'objectes solts %s"`

  5. "unknown" is missing. Source: "unknown object storage format specified via
     command line: '%s'". The translation never says the format is unknown, so
     it reads as a label of the format that was given. The sibling "unknown
     object storage format specified via %s" correctly has "és desconegut", and
     the ref command-line sibling is "el format d'emmagatzematge de referències
     especificat en la línia d'ordres és desconegut: «%s»".
     - `severity: P0`
     - `msgid: "unknown object storage format specified via command line: '%s'"`
     - `msgstr: "format d'emmagatzematge d'objectes especificat via la línia d'ordres: «%s»"`
     - `suggest_msgstr: "el format d'emmagatzematge d'objectes especificat en la línia d'ordres és desconegut: «%s»"`

  6. Meaning: "root refs" are references at the root of the ref namespace, such
     as HEAD and ORIG_HEAD (see REFS_FOR_EACH_INCLUDE_ROOT_REFS). "referències
     a l'arrel" means "references to the root", which is a different object.
     Use a noun phrase such as "referències arrel".
     - `severity: P1`
     - `msgid: "also include root refs"`
     - `msgstr: "inclou també les referències a l'arrel"`
     - `suggest_msgstr: "inclou també les referències arrel"`

  7. Wrong verb: "reinitialize" is translated as "reactivar" ("reactivate").
     The same file uses "reinicialitzar" for this verb ("s'ha intentat
     reinicialitzar el repositori amb un resum diferent").
     - `severity: P1`
     - `msgid: "attempt to reinitialize repository with different object storage format"`
     - `msgstr: "s'ha intentat reactivar el repositori amb un format d'emmagatzematge d'objectes diferent"`
     - `suggest_msgstr: "s'ha intentat reinicialitzar el repositori amb un format d'emmagatzematge d'objectes diferent"`

  8. Wrong verb: "reinitialize" is translated as "reactivar" ("reactivate").
     The same file uses "reinicialitzar" for this verb ("s'ha intentat
     reinicialitzar el repositori amb un resum diferent").
     - `severity: P1`
     - `msgid: "attempt to reinitialize repository with different object storage payload"`
     - `msgstr: "s'ha intentat reactivar el repositori amb una càrrega útil d'emmagatzematge d'objectes diferent"`
     - `suggest_msgstr: "s'ha intentat reinicialitzar el repositori amb una càrrega útil d'emmagatzematge d'objectes diferent"`

  9. Meaning: "its target is not being squashed" means the commit named by the
     squash/fixup line is not itself part of this squash. "la seva destinació
     no té un «squash» en curs" says the target does not have a squash in
     progress, which is a different claim. "cannot" is also "no s'ha pogut"
     here, while the sibling "cannot squash" strings use "no es pot".
     - `severity: P1`
     - `msgid: "cannot squash %s (%s): its target is not being squashed"`
     - `msgstr: "no s'ha pogut fer «squash» de %s (%s): la seva destinació no té un «squash» en curs"`
     - `suggest_msgstr: "no es pot fer «squash» de %s (%s): no s'està fent «squash» de la seva destinació"`

  10. Wrong state, and glossary. "is set" means the configuration variable has
      a value. The glossary maps "[is] set" to "[s'ha] definit", and this file
      uses that ("s'ha definit com a"). "està habilitat" means "is enabled",
      which is the on/off state, not "is set". "this setting" is also "aquesta
      configuració"; the glossary maps "setting" to "paràmetre".
      - `severity: P1`
      - `msgid: "hook.%s.jobs is set but '%s' looks like a hook friendly-name, not an event name; hook.<event>.jobs uses the event name (e.g. hook.post-receive.jobs), so this setting will be ignored"`
      - `msgstr: "hook.%s.jobs està habilitat però «%s» sembla un nom descriptiu de lligam, no un nom d'esdeveniment; hook.<event>.jobs usa el nom d'esdeveniment (p. ex. hook.post-receive.jobs), de manera que aquesta configuració s'ignorarà"`
      - `suggest_msgstr: "hook.%s.jobs s'ha definit però «%s» sembla un nom descriptiu de lligam, no un nom d'esdeveniment; hook.<event>.jobs usa el nom d'esdeveniment (p. ex. hook.post-receive.jobs), de manera que aquest paràmetre s'ignorarà"`

  11. Number: "the index" is the Git index (singular). "dels índexs" is plural
      ("of the indexes"). The next stash message correctly uses the singular:
      "hi ha conflictes en l'índex".
      - `severity: P1`
      - `msgid: "index merge failed"`
      - `msgstr: "ha fallat la fusió dels índexs"`
      - `suggest_msgstr: "ha fallat la fusió de l'índex"`

  12. "the range diff" is the range-diff (a diff between two commit ranges).
      This file keeps the command name "range-diff" in English. "el rang de
      diferències" means "the range of differences", which reverses the
      compound. The help text is also an infinitive ("sobreescriure") while
      neighboring option strings use the imperative ("mostra els canvis").
      - `severity: P1`
      - `msgid: "override notes behavior for the range diff"`
      - `msgstr: "sobreescriure el comportament de les notes per al rang de diferències"`
      - `suggest_msgstr: "sobreescriu el comportament de les notes per al «range-diff»"`

  13. Grammar and terminology. "descendants" is plural, but "descendent" is
      singular; several branches cannot be "a descendant". "commit" should be
      "comissió" (glossary). "al qual s'hi ha fet" doubles the complement ("al
      qual" already includes it; drop "hi"). A space was also inserted before
      %s; in the source, %s is glued to the colon because each branch name is
      prefixed with a newline.
      - `severity: P1`
      - `msgid: "the following branches cannot be rewritten as descendants of the squashed commit:%s"`
      - `msgstr: "les branques següents no es poden reescriure com a descendent del commit al qual s'hi ha fet «squash»: %s"`
      - `suggest_msgstr: "les branques següents no es poden reescriure com a descendents de la comissió de la qual s'ha fet «squash»:%s"`

  14. Modality: "nothing to squash" means there is nothing that can be squashed
      (this is an error: a range of one commit cannot be squashed). "no hi cal
      fer «squash»" means "there is no need to squash", which is advice rather
      than an impossibility. "només una única" is also redundant ("only a
      single").
      - `severity: P1`
      - `msgid: "the revision range holds a single commit; nothing to squash"`
      - `msgstr: "el rang de revisions conté només una única comissió; no hi cal fer «squash»"`
      - `suggest_msgstr: "el rang de revisions conté una sola comissió; no hi ha res per a fer «squash»"`

  15. Terminology: in this sentence "cherry-pick" and "rebase" are kept in
      English, as the glossary requires, but the peer command "revert" is
      translated as "reversió". An in-progress "git revert" is not a generic
      reversal. Keep the command name, as with the other two.
      - `severity: P2`
      - `msgid: "--merge requires an ongoing merge, cherry-pick, revert or rebase"`
      - `msgstr: "--merge requereix una fusió, un «cherry-pick», una reversió o un «rebase» en procés"`
      - `suggest_msgstr: "--merge requereix una fusió, un «cherry-pick», un «revert» o un «rebase» en procés"`

  16. Preposition: "Guide to handling merge conflicts" is a guide title. "Guia
      a la gestió" is not idiomatic Catalan ("guia a" does not mean "guide
      to"). Use "Guia per a gestionar" or "Guia de gestió".
      - `severity: P2`
      - `msgid: "Guide to handling merge conflicts"`
      - `msgstr: "Guia a la gestió dels conflictes de fusió"`
      - `suggest_msgstr: "Guia per a gestionar els conflictes de fusió"`

  17. Grammar: "If you'd like" is translated as "Si voldríeu". In Catalan, a
      "si" clause does not take the conditional ("voldríeu"); use the present
      "Si voleu".
      - `severity: P2`
      - `msgid: "If you meant to create a worktree from a remote tracking branch on\\n<remote>, you can do so by:\\n\\n    git worktree add -b %s %s <remote>/%s\\n\\nIf you'd like to always prefer some remote, e.g. 'origin',\\nconsider setting checkout.defaultRemote=origin in your config."`
      - `msgstr: "Si el que volíeu era crear un arbre de treball a partir d'una branca de seguiment remota en\\n<remot>, podeu fer-ho així:\\n\\n    git worktree add -b %s %s <remot>/%s\\n\\nSi voldríeu preferir sempre algun remot, p. ex. «origin»,\\nconsidereu establir checkout.defaultRemote=origin en la vostra configuració."`
      - `suggest_msgstr: "Si el que volíeu era crear un arbre de treball a partir d'una branca de seguiment remota en\\n<remot>, podeu fer-ho així:\\n\\n    git worktree add -b %s %s <remot>/%s\\n\\nSi voleu preferir sempre algun remot, p. ex. «origin»,\\nconsidereu establir checkout.defaultRemote=origin en la vostra configuració."`

  18. Three defects. (1) Stray ASCII apostrophe after the closing guillemet in
      "migrar a «reftables»'." — the source ends with "reftables." and has no
      extra quote. (2) "filesystem" is reduced to "sistema" ("system"); it
      should stay a filesystem ("sistema de fitxers"). (3) "backend" is "motor
      d'emmagatzematge", but this file already uses "rerefons" for backend
      ("rerefons de fusió", "rerefons SSL").
      - `severity: P2`
      - `msgid: "You're on a case-insensitive filesystem, and the remote you are\\ntrying to fetch from has references that only differ in casing. It\\nis impossible to store such references with the 'files' backend. You\\ncan either accept this as-is, in which case you won't be able to\\nstore all remote references on disk. Or you can alternatively\\nmigrate your repository to use the 'reftable' backend with the\\nfollowing command:\\n\\n    git refs migrate --ref-storage-format=reftable\\n\\nPlease keep in mind that not all implementations of Git support this\\nnew format yet. So if you use tools other than Git to access this\\nrepository it may not be an option to migrate to reftables.\\n"`
      - `msgstr: "Sou en un sistema que no distingeix majúscules i minúscules\\ni el remot del qual esteu intentant obtenir té referències que\\nnomés es diferencien en l'ús de majúscules i minúscules.\\nÉs impossible guardar aquestes referències amb el motor \\nd'emmagatzematge «files». Podeu acceptar-ho tal com és;\\nen aquest cas, no podreu guardar totes les referències remotes\\nen disc. Alternativament, podeu migrar el vostre repositori\\nperquè use el motor d'emmagatzematge «reftable» amb l'ordre:\\n\\n    git refs migrate --ref-storage-format=reftable\\n\\nTingueu en compte que no totes les implementacions de Git\\nadmeten aquest format encara. Per tant, si useu eines diferents\\nde Git per a accedir a aquest repositori, potser no és una opció\\nmigrar a «reftables»'.\\n"`
      - `suggest_msgstr: "Sou en un sistema de fitxers que no distingeix majúscules i minúscules\\ni el remot del qual esteu intentant obtenir té referències que\\nnomés es diferencien en l'ús de majúscules i minúscules.\\nÉs impossible guardar aquestes referències amb el rerefons \\n«files». Podeu acceptar-ho tal com és;\\nen aquest cas, no podreu guardar totes les referències remotes\\nen disc. Alternativament, podeu migrar el vostre repositori\\nperquè use el rerefons «reftable» amb l'ordre:\\n\\n    git refs migrate --ref-storage-format=reftable\\n\\nTingueu en compte que encara no totes les implementacions de Git\\nadmeten aquest format. Per tant, si useu eines diferents\\nde Git per a accedir a aquest repositori, potser no és una opció\\nmigrar a «reftables».\\n"`

  19. Address form: "Disable" is translated with the "tu" imperative
      "Desactiva". Parallel advice in this file uses the "vosaltres" form, for
      example "Desactiveu aquest missatge executant".
      - `severity: P2`
      - `msgid: "\\nDisable this message with \\\"git config set --global advice.%s false\\\""`
      - `msgstr: "\\nDesactiva aquest missatge amb «git config set --global advice.%s false»"`
      - `suggest_msgstr: "\\nDesactiveu aquest missatge amb «git config set --global advice.%s false»"`

  20. Terminology: the glossary maps "commit" to "comissió", and the other new
      history strings use "comissió". This one leaves the English word "commit".
      - `severity: P2`
      - `msgid: "failed writing squashed commit"`
      - `msgstr: "ha fallat l'escriptura del commit del qual s'ha fet «squash»"`
      - `suggest_msgstr: "ha fallat l'escriptura de la comissió de la qual s'ha fet «squash»"`

  21. Contraction: "de ignore-revs" must be "d'ignore-revs" before a vowel. The
      sibling file message in this same update already uses "d'ignore-revs".
      - `severity: P2`
      - `msgid: "ignoring overly large ignore-revs blob '%s'"`
      - `msgstr: "s'ignorarà el blob «%s» de ignore-revs per ser massa gran"`
      - `suggest_msgstr: "s'ignorarà el blob «%s» d'ignore-revs per ser massa gran"`

  22. An extra period was added. The source has no period: "index entry path is
      too long (%<PRIuMAX> bytes)". The similar message "el camí és massa llarg
      (%d caràcter, SHA1: %s): %s" does not add one.
      - `severity: P2`
      - `msgid: "index entry path is too long (%<PRIuMAX> bytes)"`
      - `msgstr: "el camí de l'entrada a l'índex és massa llarg (%<PRIuMAX> octets)."`
      - `suggest_msgstr: "el camí de l'entrada a l'índex és massa llarg (%<PRIuMAX> octets)"`

  23. Terminology: "parent" is left in English. This file translates the same
      Git term as "pare" ("el pare %s duplicat", "la comissió pare %s", "el
      pare per al graf de comissions").
      - `severity: P2`
      - `msgid: "parent %s of commit %s is outside the revision range"`
      - `msgstr: "el parent %s de la comissió %s és fora del rang de revisions"`
      - `suggest_msgstr: "el pare %s de la comissió %s és fora del rang de revisions"`

  24. Consistency: "please" is "per favor" here, but the rest of this file,
      including the sibling sentence "squashing %s (%s) would overwrite
      'squash!' message", uses "si us plau".
      - `severity: P2`
      - `msgid: "squashing %s (%s) would discard its message, please combine them using '--edit'"`
      - `msgstr: "fer «squash» de %s (%s) descartaria el seu missatge; per favor, combineu-los usant «--edit»"`
      - `suggest_msgstr: "fer «squash» de %s (%s) descartaria el seu missatge; si us plau, combineu-los usant «--edit»"`

  25. Number: "ref storage" is singular "referència" here, but the command-line
      sibling and the option help use the plural "format d'emmagatzematge de
      referències".
      - `severity: P2`
      - `msgid: "unknown ref storage format specified via %s: '%s'"`
      - `msgstr: "el format d'emmagatzematge de referència especificat via %s és desconegut: «%s»"`
      - `suggest_msgstr: "el format d'emmagatzematge de referències especificat via %s és desconegut: «%s»"`

  26. This is the help line for "git config --type=<type>": "value is given
      this type" describes how the option interprets the value. "s'ha donat
      aquest tipus al valor" is a past-tense report ("this type was given to
      the value"), not a description of the option. Use the present.
      - `severity: P2`
      - `msgid: "value is given this type"`
      - `msgstr: "s'ha donat aquest tipus al valor"`
      - `suggest_msgstr: "es dona aquest tipus al valor"`

  - Translation checks: no saved check results
