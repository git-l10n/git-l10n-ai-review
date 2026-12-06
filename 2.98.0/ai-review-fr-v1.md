🔍 Review Report

  - Review file: po/fr.po
  - Review range: git-po/master..HEAD
  - Base commit: 566b6997dd47 (git-po/master)
  - Head commit: 4d87e94f3501 (HEAD)
  - Commits: 1
    - 91a603def712 l10n: fr: update translation for v2.98

  - Review score: 94/100
  - Total entries: 160
  - Perfect (no issue): 141
  - With issues: 19

  - Critical (P0): 1
  - Major (P1): 7
  - Minor (P2): 11

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. The backend name and two clauses do not match the source. Source keeps the
     storage backend name 'files' in "with the 'files' backend". Translation
     writes "avec le backend 'file'", dropping the final s, so the message
     names a backend that does not exist. "you won't be able to store all
     remote references on disk" is translated as "vous ne pourrez pas stocker
     tous les distants sur le disque", which means all remotes rather than all
     remote references. "it may not be an option to migrate to reftables" is
     translated as "la migration vers reftable pourrait donc ne pas être
     pertinente" ("might therefore not be relevant"), which does not mean "may
     not be an option". Also, "filesystem" is "système de fichier" (singular;
     usual French is "système de fichiers"), glossary "remote" is "serveur
     distant" rather than "le distant", and "trying to fetch" is "souhaitez
     récupérer" ("wish to fetch") rather than "essayez de récupérer".
     - `severity: P0`
     - `msgid: "You're on a case-insensitive filesystem, and the remote you are\\ntrying to fetch from has references that only differ in casing. It\\nis impossible to store such references with the 'files' backend. You\\ncan either accept this as-is, in which case you won't be able to\\nstore all remote references on disk. Or you can alternatively\\nmigrate your repository to use the 'reftable' backend with the\\nfollowing command:\\n\\n    git refs migrate --ref-storage-format=reftable\\n\\nPlease keep in mind that not all implementations of Git support this\\nnew format yet. So if you use tools other than Git to access this\\nrepository it may not be an option to migrate to reftables.\\n"`
     - `msgstr: "Vous êtes sur un système de fichier non sensible à la casse,\\net le distant duquel vous souhaitez récupérer a des références\\nqui ne diffèrent que par la casse\u00a0; il est impossible de stocker\\nde telles références avec le backend 'file'. Vous pouvez l'accepter\\ntel quel, auquel cas vous ne pourrez pas stocker tous les distants\\nsur le disque. Ou sinon, vous pouvez migrer votre dépôt pour utiliser\\nle backend 'reftable' avec la commande suivante\u00a0:\\n\\n    git refs migrate --ref-storage-format=reftable\\n\\nVeuillez garder à l'esprit que ce format n'est pas encore géré pour toutes les\\nimplémentations de Git. Si vous utilisez d'autres outils que Git pour accéder\\nà ce dépôt, la migration vers reftable pourrait donc ne pas être pertinente.\\n"`
     - `suggest_msgstr: "Vous êtes sur un système de fichiers insensible à la casse,\\net le serveur distant depuis lequel vous essayez de récupérer a des références\\nqui ne diffèrent que par la casse. Il est impossible de stocker\\nde telles références avec le backend 'files'. Vous pouvez l'accepter\\ntel quel, auquel cas vous ne pourrez pas stocker toutes les références distantes\\nsur le disque. Vous pouvez aussi migrer votre dépôt pour utiliser\\nle backend 'reftable' avec la commande suivante\u00a0:\\n\\n    git refs migrate --ref-storage-format=reftable\\n\\nVeuillez garder à l'esprit que toutes les implémentations de Git ne gèrent pas encore\\nce nouveau format. Si vous utilisez d'autres outils que Git pour accéder\\nà ce dépôt, la migration vers reftable n'est peut-être pas une option.\\n"`

  2. Inconsistent with the sibling messages for "The <src> part of the
     refspec". Those use "La partie <source> du spécificateur de référence".
     This one says "La partie <source> de la refspec ('%s') est un ID d'objet
     qui n'existe pas.\n", which keeps the English word "refspec" and agrees it
     as feminine ("la refspec") instead of the established term "spécificateur
     de référence".
     - `severity: P1`
     - `msgid: "The <src> part of the refspec ('%s') is an object ID that doesn't exist.\\n"`
     - `msgstr: "La partie <source> de la refspec ('%s') est un ID d'objet qui n'existe pas.\\n"`
     - `suggest_msgstr: "La partie <source> du spécificateur de référence ('%s') est un ID d'objet qui n'existe pas.\\n"`

  3. "payload" here is the part of a storage-format URI after "://", compared
     when reinitializing, not a data payload. "charge utile" does not say that.
     Source: "attempt to reinitialize repository with different object storage
     payload". Translation: "tentative de réinitialisation du dépôt avec une
     charge utile de stockage d'objets différente". The parallel message
     "attempt to reinitialize repository with different hash" uses "essai de
     réinitialisation", so "tentative" is also inconsistent.
     - `severity: P1`
     - `msgid: "attempt to reinitialize repository with different object storage payload"`
     - `msgstr: "tentative de réinitialisation du dépôt avec une charge utile de stockage d'objets différente"`
     - `suggest_msgstr: "essai de réinitialisation du dépôt avec un paramètre de stockage d'objets différent"`

  4. Same problem as the object-storage payload message. "payload" is the part
     of a reference-storage URI after "://", not "charge utile". Source:
     "attempt to reinitialize repository with different reference storage
     payload". Translation: "tentative de réinitialisation du dépôt avec une
     charge utile de stockage de références différente". "tentative" is also
     inconsistent with "essai de réinitialisation" used for "attempt to
     reinitialize repository with different hash".
     - `severity: P1`
     - `msgid: "attempt to reinitialize repository with different reference storage payload"`
     - `msgstr: "tentative de réinitialisation du dépôt avec une charge utile de stockage de références différente"`
     - `suggest_msgstr: "essai de réinitialisation du dépôt avec un paramètre de stockage de références différent"`

  5. Placeholder <tree-ish> is translated as "arbresque" in
     "[<rév>:<chemin|arbresque> | --path=<chemin|arbresque> <rév>]". The
     glossary maps "tree-ish" to "arbre ou apparenté", and the rest of this
     file uses the short form "arbre-esque" (including the updated git
     check-attr lines in this same change). "arbresque" is a different word.
     - `severity: P1`
     - `msgid: "git cat-file (--textconv | --filters)\\n             [<rev>:<path|tree-ish> | --path=<path|tree-ish> <rev>]"`
     - `msgstr: "git cat-file (--textconv | --filters)\\n             [<rév>:<chemin|arbresque> | --path=<chemin|arbresque> <rév>]"`
     - `suggest_msgstr: "git cat-file (--textconv | --filters)\\n             [<rév>:<chemin|arbre-esque> | --path=<chemin|arbre-esque> <rév>]"`

  6. The usage synopsis is missing a closing bracket. Source: "[(--trailer
     <token>[(=|:)<value>])...]". Translation: "[(--trailer
     <jeton>[(=|:)<valeur>)...]". The ']' that closes "[(=|:)<value>]" was
     dropped, so the synopsis is not valid command syntax.
     - `severity: P1`
     - `msgid: "git tag [-a | -s | -u <key-id>] [-f] [-m <msg> | -F <file>] [-e]\\n        [(--trailer <token>[(=|:)<value>])...]\\n        <tagname> [<commit> | <object>]"`
     - `msgstr: "git tag [-a | -s | -u <id-clé>] [-f] [-m <message> | -F <fichier>] [-e]\\n        [(--trailer <jeton>[(=|:)<valeur>)...]\\n        <nom-d-étiquette> [<commit> | <objet>]"`
     - `suggest_msgstr: "git tag [-a | -s | -u <id-clé>] [-f] [-m <message> | -F <fichier>] [-e]\\n        [(--trailer <jeton>[(=|:)<valeur>])...]\\n        <nom-d-étiquette> [<commit> | <objet>]"`

  7. Word order splits the object identity. The source is "missing %s object
     %s" with the object type first and the object id second (for example
     "missing blob object <oid>"). Translation "objet %s manquant %s" places
     "manquant" between the type and the id ("objet blob manquant <oid>"), so
     the id is no longer part of the noun phrase. Use "objet %s %s manquant"
     ("objet blob <oid> manquant").
     - `severity: P1`
     - `msgid: "missing %s object %s"`
     - `msgstr: "objet %s manquant %s"`
     - `suggest_msgstr: "objet %s %s manquant"`

  8. "leading" is missing. Source: "remove <num> leading slashes from
     traditional diff paths" (git apply -p, which strips slashes from the front
     of a path). Translation: "supprimer <nombre> barres obliques des chemins
     traditionnels de diff", which means remove that many slashes anywhere. A
     nearby message translates "leading pathname component" as "composant de
     préfixe de chemin".
     - `severity: P1`
     - `msgid: "remove <num> leading slashes from traditional diff paths"`
     - `msgstr: "supprimer <nombre> barres obliques des chemins traditionnels de diff"`
     - `suggest_msgstr: "supprimer <nombre> barres obliques de préfixe des chemins de diff traditionnels"`

  9. Terminology in the interactive rebase todo help does not match the
     glossary or the source. "using shell" is "dans un shell"; the glossary
     maps "shell" to "interpréteur de commandes". "stop for amending" is
     "s'arrêter pour le modifier", which drops "amend" (this file elsewhere
     uses "amender" / "corriger (amend)"). "meld into previous commit" for the
     squash command is "le fusionner avec le précédent", which collides with
     merge / "fusion" in the same help text; this update translates the history
     squash command with "écraser". Each command line also has a leading space
     the source does not have (source "\np, pick", translation "\n p, pick").
     - `severity: P2`
     - `msgid: "\\nCommands:\\np, pick <commit> = use commit\\nr, reword <commit> = use commit, but edit the commit message\\ne, edit <commit> = use commit, but stop for amending\\ns, squash <commit> = use commit, but meld into previous commit\\nf, fixup [-C | -c] <commit> = like \\\"squash\\\" but keep only the previous\\n                   commit's log message, unless -C is used, in which case\\n                   keep only this commit's message; -c is same as -C but\\n                   opens the editor\\nx, exec <command> = run command (the rest of the line) using shell\\nb, break = stop here (continue rebase later with 'git rebase --continue')\\nd, drop <commit> = remove commit\\nl, label <label> = label current HEAD with a name\\nt, reset <label> = reset HEAD to a label\\nm, merge [-C <commit> | -c <commit>] <label> [# <oneline>]\\n        create a merge commit using the original merge commit's\\n        message (or the oneline, if no original merge commit was\\n        specified); use -c <commit> to reword the commit message\\nu, update-ref <ref> = track a placeholder for the <ref> to be updated\\n                      to this position in the new commits. The <ref> is\\n                      updated at the end of the rebase\\n\\nThese lines can be re-ordered; they are executed from top to bottom.\\n"`
     - `msgstr: "\\nCommandes\u00a0:\\n p, pick <commit> = utiliser le commit\\n r, reword <commit> = utiliser le commit, mais reformuler son message\\n e, edit <commit> = utiliser le commit, mais s'arrêter pour le modifier\\n s, squash <commit> = utiliser le commit, mais le fusionner avec le précédent\\n f, fixup [-C | -c] <commit> = comme \\\"squash\\\", mais en ne gardant que le message\\n                    du commit précédent, à moins que -C ne soit utilisé, auquel cas,\\n                    ne conserver que le message de ce commit\u00a0; -c est identique à -C mais ouvre\\n                    un éditeur\\n x, exec <commande> = lancer la commande (reste de la ligne) dans un shell\\n b, break = s'arrêter ici (on peut continuer ensuite avec 'git rebase --continue')\\n d, drop <commit> = supprimer le commit\\n l, label <étiquette> = étiqueter la HEAD courante avec un nom\\n t, reset <étiquette> = réinitialiser HEAD à une étiquette\\n m, merge [-C <commit> | -c <commit>] <étiquette> [# <uniligne>]\\n         créer un commit de fusion utilisant le message de fusion original\\n         (ou l'uniligne, si aucun commit de fusion n'a été spécifié).\\n         Utilisez -c <commit> pour reformuler le message de validation.\\n u, update-ref <réf> = suivre un espace réservé pour la <réf> à mettre à jour\\n                       à cette position dans les nouveaux commits. La <réf> est\\n                       mise à jour à la fin du rebasage\\n\\nVous pouvez réordonner ces lignes\u00a0; elles sont exécutées de haut en bas.\\n"`
     - `suggest_msgstr: "\\nCommandes\u00a0:\\np, pick <commit> = utiliser le commit\\nr, reword <commit> = utiliser le commit, mais reformuler son message\\ne, edit <commit> = utiliser le commit, mais s'arrêter pour l'amender\\ns, squash <commit> = utiliser le commit, mais l'intégrer au commit précédent\\nf, fixup [-C | -c] <commit> = comme \\\"squash\\\", mais en ne gardant que le message\\n                    du commit précédent, à moins que -C ne soit utilisé, auquel cas\\n                    ne conserver que le message de ce commit\u00a0; -c est identique à -C mais ouvre\\n                    un éditeur\\nx, exec <commande> = lancer la commande (reste de la ligne) avec l'interpréteur de commandes\\nb, break = s'arrêter ici (on peut continuer ensuite avec 'git rebase --continue')\\nd, drop <commit> = supprimer le commit\\nl, label <étiquette> = étiqueter la HEAD courante avec un nom\\nt, reset <étiquette> = réinitialiser HEAD à une étiquette\\nm, merge [-C <commit> | -c <commit>] <étiquette> [# <uniligne>]\\n         créer un commit de fusion utilisant le message de fusion original\\n         (ou l'uniligne, si aucun commit de fusion n'a été spécifié).\\n         Utilisez -c <commit> pour reformuler le message de validation.\\nu, update-ref <réf> = suivre un espace réservé pour la <réf> à mettre à jour\\n                       à cette position dans les nouveaux commits. La <réf> est\\n                       mise à jour à la fin du rebasage\\n\\nVous pouvez réordonner ces lignes\u00a0; elles sont exécutées de haut en bas.\\n"`

  10. "Or make an alias:" is translated as "Ou créer un alias" + narrow
      no-break space + ":", an infinitive with no subject, so the sentence is
      not grammatical. Use an imperative such as "Ou créez un alias". The next
      hint line also has a stray space before the tab ("astuce" + narrow
      no-break space + ": \tgit log") that the source ("hint:\tgit log") and
      the alias line do not have.
      - `severity: P2`
      - `msgid: "\\nhint: You can replace 'git whatchanged <opts>' with:\\nhint:\\tgit log <opts> --raw --no-merges\\nhint: Or make an alias:\\nhint:\\tgit config set --global alias.whatchanged 'log --raw --no-merges'\\n\\n"`
      - `msgstr: "\\nastuce\u202f: vous pouvez remplacer 'git whatchanged <options>' par\u202f:\\nastuce\u202f: \\tgit log <options> --raw --no-merges\\nastuce\u202f: Ou créer un alias\u202f:\\nastuce\u202f:\\tgit config set --global alias.whatchanged 'log --raw --no-merges'\\n\\n"`
      - `suggest_msgstr: "\\nastuce\u202f: vous pouvez remplacer 'git whatchanged <options>' par\u202f:\\nastuce\u202f:\\tgit log <options> --raw --no-merges\\nastuce\u202f: Ou créez un alias\u202f:\\nastuce\u202f:\\tgit config set --global alias.whatchanged 'log --raw --no-merges'\\n\\n"`

  11. "its target is not being squashed" means the target commit is not part of
      this squash operation. "sa cible n'est pas écrasée" reads as a finished
      state ("has not been squashed"). Source: "cannot squash %s (%s): its
      target is not being squashed". Translation: "impossible d'écraser %s (%s)
      : sa cible n'est pas écrasée".
      - `severity: P2`
      - `msgid: "cannot squash %s (%s): its target is not being squashed"`
      - `msgstr: "impossible d'écraser %s (%s) : sa cible n'est pas écrasée"`
      - `suggest_msgstr: "impossible d'écraser %s (%s) : sa cible ne fait pas partie de l'écrasement"`

  12. The glossary maps "entry" to "élément" and "pack" to "paquet". "entrée du
      paquet" does not follow that. Source: "failed to load pack entry".
      Translation: "échec du chargement de l'entrée du paquet".
      - `severity: P2`
      - `msgid: "failed to load pack entry"`
      - `msgstr: "échec du chargement de l'entrée du paquet"`
      - `suggest_msgstr: "échec du chargement de l'élément du paquet"`

  13. The same placeholder <pathspec>... is "<spéc-de-chemin>..." in the
      updated history and last-modified synopses, but plural
      "<spéc-de-chemins>..." here. Source: "[<pathspec>...]". Translation:
      "[<spéc-de-chemins>...]".
      - `severity: P2`
      - `msgid: "git clean [-d] [-f] [-i] [-n] [-q] [-e <pattern>] [-x | -X] [--] [<pathspec>...]"`
      - `msgstr: "git clean [-d] [-f] [-i] [-n] [-q] [-e <motif>] [-x | -X] [--] [<spéc-de-chemins>...]"`
      - `suggest_msgstr: "git clean [-d] [-f] [-i] [-n] [-q] [-e <motif>] [-x | -X] [--] [<spéc-de-chemin>...]"`

  14. "looks like a hook friendly-name, not an event name" is "ressemble à un
      nom convivial de crochet, pas un nom d'événement". The parallel "à" is
      missing; it should be "pas à un nom d'événement".
      - `severity: P2`
      - `msgid: "hook.%s.jobs is set but '%s' looks like a hook friendly-name, not an event name; hook.<event>.jobs uses the event name (e.g. hook.post-receive.jobs), so this setting will be ignored"`
      - `msgstr: "hook.%s.jobs est défini mais '%s' ressemble à un nom convivial de crochet, pas un nom d'événement ; hook.<événement>.jobs utilise le nom d'événement (ex. hook.post-receive.jobs), donc ce paramètre sera ignoré"`
      - `suggest_msgstr: "hook.%s.jobs est défini mais '%s' ressemble à un nom convivial de crochet, pas à un nom d'événement ; hook.<événement>.jobs utilise le nom d'événement (ex. hook.post-receive.jobs), donc ce paramètre sera ignoré"`

  15. "ignoring %s (%s)" is what the program is doing now, but "ignoré %s (%s)"
      puts a masculine past participle before the object and cannot agree with
      it. Other "ignoring ..." lines in this file name the object first or use
      a finite verb. Source: "ignoring %s (%s): message body is empty".
      Translation: "ignoré %s (%s) : le corps du message est vide".
      - `severity: P2`
      - `msgid: "ignoring %s (%s): message body is empty"`
      - `msgstr: "ignoré %s (%s) : le corps du message est vide"`
      - `suggest_msgstr: "on ignore %s (%s) : le corps du message est vide"`

  16. "override" is stronger than "modifier" ("modify"). The option replaces
      the notes behavior for the range diff, it does not merely change it.
      Source: "override notes behavior for the range diff". Translation:
      "modifier le comportement des notes pour la diff de plage".
      - `severity: P2`
      - `msgid: "override notes behavior for the range diff"`
      - `msgstr: "modifier le comportement des notes pour la diff de plage"`
      - `suggest_msgstr: "outrepasser le comportement des notes pour la diff de plage"`

  17. Glossary maps "remote" to "distante (ou serveur distant)". Translation
      uses "le distant" as a masculine noun: "le distant a annoncé un nom de
      référence invalide '%s', ignoré". Source: "remote advertised invalid ref
      name '%s', ignoring".
      - `severity: P2`
      - `msgid: "remote advertised invalid ref name '%s', ignoring"`
      - `msgstr: "le distant a annoncé un nom de référence invalide '%s', ignoré"`
      - `suggest_msgstr: "le serveur distant a annoncé un nom de référence invalide '%s', ignoré"`

  18. Glossary maps "remote" to "distante (ou serveur distant)". Translation
      uses "le distant" as a masculine noun: "le distant a annoncé une cible de
      symref invalide '%s', ignorée". Source: "remote advertised invalid
      symref-target '%s', ignoring". "ignorée" correctly agrees with feminine
      "cible".
      - `severity: P2`
      - `msgid: "remote advertised invalid symref-target '%s', ignoring"`
      - `msgstr: "le distant a annoncé une cible de symref invalide '%s', ignorée"`
      - `suggest_msgstr: "le serveur distant a annoncé une cible de symref invalide '%s', ignorée"`

  19. "as descendants" is "comme descendants", which does not agree with
      feminine "branches" and lacks the article ("comme des descendants").
      Source: "the following branches cannot be rewritten as descendants of the
      squashed commit:%s". Translation: "les branches suivantes ne peuvent pas
      être réécrites comme descendants du commit écrasé" + narrow no-break
      space + ": %s". The source has no space between the colon and %s, and %s
      already begins with a newline; the extra space is trailing whitespace on
      that line.
      - `severity: P2`
      - `msgid: "the following branches cannot be rewritten as descendants of the squashed commit:%s"`
      - `msgstr: "les branches suivantes ne peuvent pas être réécrites comme descendants du commit écrasé\u202f: %s"`
      - `suggest_msgstr: "les branches suivantes ne peuvent pas être réécrites comme des descendants du commit écrasé:%s"`

