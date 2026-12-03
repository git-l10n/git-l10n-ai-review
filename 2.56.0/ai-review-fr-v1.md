🔍 Review Report

  - Review score: 96/100
  - Total entries: 277
  - Perfect (no issue): 247
  - With issues: 30

  - Critical (score 0): 0
  - Major (score 1): 5
  - Minor (score 2): 25

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (score < 3)

    1. "By default, updating the current branch in a non-bare repository\\nis
       denied, because it will make the index and work tree inconsistent\\nwith
       what you pushed, and will require 'git reset --hard' to match\\nthe work
       tree to HEAD.\\n\\nYou can set the 'receive.denyCurrentBranch'
       configuration variable\\nto 'ignore' or 'warn' in the remote repository
       to allow pushing into\\nits current branch; however, this is not
       recommended unless you\\narranged to update its work tree to match what
       you pushed in some\\nother way.\\n\\nTo squelch this message and still
       keep the default behaviour, set\\n'receive.denyCurrentBranch'
       configuration variable to 'refuse'."
       - score: 1
       - description: Spelling: 'réfusé' is a misspelling of 'refusé', visible in
         a user-facing error message.
       - suggest-msgstr: "Par défaut, mettre à jour la branche actuelle dans un
         dépôt non-nu\\nest refusé parce que cela rendrait l'index et l'arbre de
         travail\\ninconsistants avec ce que vous avez poussé et
         nécessiterait\\n'git reset --hard' pour réaligner l'arbre de travail
         avec HEAD.\\n\\nVous pouvez régler « receive.denyCurrentBranch » à
         'ignore' ou\\n'warn' dans le dépôt distant pour permettre la poussée
         dans la\\nbranche actuelle ; cependant, ce n'est pas recommandé à moins
         que\\nvous ayez déjà mis à jour son arbre de travail par un moyen
         détourné\\npour correspondre à ce que vous avez poussé.\\n\\nPour
         éliminer ce message et conserver le comportement par défaut,\\nréglez «
         receive.denyCurrentBranch » à 'refuse'."

    2. "The following untracked working tree files would be overwritten by
       merge:\\n%%sPlease move or remove them before you merge."
       - score: 1
       - description: Accuracy: 'overwritten' is translated as 'effacés'
         (deleted/erased), which changes the meaning; the checkout variant
         correctly uses 'écrasés'.
       - suggest-msgstr: "Les fichiers suivants non suivis de l'arbre de travail
         seraient écrasés par la fusion :\\n%%sVeuillez renommer ou effacer ces
         fichiers avant la fusion."

    3. "The main working tree cannot be locked or unlocked"
       - score: 1
       - description: Grammar agreement: 'arbre' is masculine, so the
         adjectives/participles must be 'principal', 'verrouillé' and
         'déverrouillé'.
       - suggest-msgstr: "L'arbre de travail principal ne peut pas être
         verrouillé ou déverrouillé"

    4. "append <mark> on broken working tree (default: \\\"-broken\\\")"
       - score: 1
       - description: Grammar agreement: 'arbre' is masculine, so the past
         participle must be 'cassé'.
       - suggest-msgstr: "ajouter <marque> si l'arbre de travail est cassé
         (défaut : \\\"-broken\\\")"

    5. "execution succeeded: %s\\nbut left changes to the index and/or the
       working tree.\\nCommit or stash your changes, and then run\\n\\n  git
       rebase --continue\\n\\n"
       - score: 1
       - description: Grammar/number agreement: 'modification' must be plural
         ('vos modifications') to agree with the possessive and the preceding
         context.
       - suggest-msgstr: "l'exécution a réussi : %s\\nmais a laissé des
         modifications dans l'index ou l'arbre de travail.\\nValidez ou remisez
         vos modifications, puis lancez\\n\\n  git rebase --continue\\n\\n"

    6. "%s: hash-path mismatch, found at: %s"
       - score: 2
       - description: Accuracy: 'hash-path mismatch' is rendered as 'incohérence
         de hachage', losing the 'path' component and making the error sound like
         a generic hash mismatch.
       - suggest-msgstr: "%s : incohérence entre le hachage et le chemin, trouvé
         à : %s"

    7. "'%s' is a missing but already registered worktree;\\nuse '%s -f' to
       override, or 'prune' or 'remove' to clear"
       - score: 2
       - description: Context fit: 'to clear' (remove the stale registration) is
         translated as 'pour corriger', which is too vague; the user cannot tell
         the command will delete/clean up the stale worktree record.
       - suggest-msgstr: "'%s' est un arbre-de-travail manquant mais déjà
         enregistré ;\\nutilisez '%s -f' pour passer outre, ou 'prune' ou
         'remove' pour les effacer"

    8. "'%s' is a missing but locked worktree;\\nuse '%s -f -f' to override, or
       'unlock' and 'prune' or 'remove' to clear"
       - score: 2
       - description: Context fit: same as above, 'to clear' is rendered too
         vaguely as 'pour corriger'.
       - suggest-msgstr: "'%s' est un arbre-de-travail manquant mais verrouillé
         ;\\nutilisez '%s -f -f' pour passer outre, ou 'unlock' et 'prune' ou
         'remove' pour les effacer"

    9. "Auto-creating promisor remote '%s' for URL '%s'\\n"
       - score: 2
       - description: Terminology/fluency: 'distant de prometteur' is unidiomatic
         in French; the standard rendering is the adjectival form 'distant
         prometteur' (or 'serveur distant prometteur').
       - suggest-msgstr: "Création automatique du distant prometteur '%s' pour
         l'URL '%s'\\n"

    10. "Cannot save the current worktree state"
        - score: 2
        - description: Register/fluency: 'sauver' is colloquial; in technical
          documentation the standard verb is 'sauvegarder'.
        - suggest-msgstr: "Impossible de sauvegarder l'état courant de
          l'arbre-de-travail"

    11. "If you meant to check out a remote tracking branch on <remote>,\\nyou
          can do so by fully qualifying the name with the --track option:\\n\\n
          git %s --track <remote>/%s\\n\\nIf you'd like to always have checkouts
          of an ambiguous name prefer\\none remote, e.g. the 'origin' remote,
          consider setting\\ncheckout.defaultRemote=origin in your config."
        - score: 2
        - description: Grammar agreement: 'branche' is feminine, so the adjective
          should be 'distante' ('branche de suivi distante'), not 'distant'.
        - suggest-msgstr: "Si vous vouliez extraire une branche de suivi distante
          sur <distant>,\\nvous pouvez le faire en qualifiant complètement le nom
          avec l'option --track :\\n\\n    git %s --track <distant>/%s\\n\\nSi
          vous souhaitez que les extractions d'un nom ambigu
          privilégient\\ntoujours un distant, par exemple le distant 'origin',
          envisagez de définir\\ncheckout.defaultRemote=origin dans votre
          configuration."

    12. "If you meant to create a worktree from a remote tracking branch
          on\\n<remote>, you can do so by:\\n\\n    git worktree add -b %s %s
          <remote>/%s\\n\\nIf you'd like to always prefer some remote, e.g.
          'origin',\\nconsider setting checkout.defaultRemote=origin in your
          config."
        - score: 2
        - description: Grammar agreement: same as above, 'branche de suivi
          distante' should use the feminine form 'distante'.
        - suggest-msgstr: "Si vous vouliez créer un arbre-de-travail depuis une
          branche de suivi distante\\nsur <distant>, vous pouvez le faire ainsi
          :\\n\\n    git worktree add -b %s %s <distant>/%s\\n\\nSi vous
          souhaitez toujours privilégier un distant, par exemple
          'origin',\\nenvisagez de définir checkout.defaultRemote=origin dans
          votre configuration."

    13. "No local or remote refs exist despite at least one remote\\npresent,
          stopping; use 'add -f' to override or fetch a remote first"
        - score: 2
        - description: Terminology/consistency: the glossary translates 'to
          fetch' as 'rapatrier', but 'récupérer' is used here; 'réf' is also an
          informal abbreviation and 'on arrête' is colloquial for a CLI message.
        - suggest-msgstr: "Aucune référence locale ou distante n'existe malgré la
          présence d'au moins un distant,\\narrêt ; utilisez 'add -f' pour passer
          outre ou rapatriez le distant en premier"

    14. "Skipping '%s' (branch.%s.deleteMerged is false)\\n"
        - score: 2
        - description: Context fit: the source is a present-progressive status
          message ('Skipping'), but the translation uses a past participle
          ('Ignoré'), which reads as 'Ignored' rather than an in-progress skip.
        - suggest-msgstr: "Saut de '%s' (branch.%s.deleteMerged vaut false)\\n"

    15. "Would delete remote-tracking branch %s (was %s).\\n"
        - score: 2
        - description: Grammar agreement: 'branche' is feminine, so the adjective
          should be 'distante'.
        - suggest-msgstr: "Supprimerait la branche de suivi distante %s
          (précédemment %s).\\n"

    16. "accepted promisor remote '%s' not found"
        - score: 2
        - description: Terminology/fluency: 'distant de prometteur' is
          unidiomatic; use the adjectival form 'distant prometteur accepté'.
        - suggest-msgstr: "distant prometteur accepté '%s' non trouvé"

    17. "apply a patch without touching the working tree"
        - score: 2
        - description: Number agreement: the source singular 'a patch' is
          translated with the plural 'les rustines'; use the singular 'une
          rustine' for consistency.
        - suggest-msgstr: "appliquer une rustine sans toucher à l'arbre de
          travail"

    18. "cannot do a partial commit during a revert."
        - score: 2
        - description: Terminology consistency: the Git command 'revert' is
          usually left as 'revert' or rendered as 'annulation' in French Git
          documentation; 'inversion' is ambiguous and not the established term.
        - suggest-msgstr: "impossible de faire une validation partielle pendant
          un revert."

    19. "could not read bad term from file '%s'"
        - score: 2
        - description: Fluency: 'terme mauvais' is a literal calque; in French it
          reads more naturally as 'terme de mauvais' or with typographic quotes
          ('terme « mauvais »').
        - suggest-msgstr: "impossible de lire le terme « mauvais » depuis le
          fichier '%s'"

    20. "could not read good term from file '%s'"
        - score: 2
        - description: Fluency: 'terme bon' is a literal calque; use 'terme de
          bon' or typographic quotes for the custom term.
        - suggest-msgstr: "impossible de lire le terme « bon » depuis le fichier
          '%s'"

    21. "fetch updated the current branch head.\\nfast-forwarding your working
          tree from\\ncommit %s."
        - score: 2
        - description: Terminology consistency: the glossary translates 'to
          fetch' as 'rapatrier'; using the generic 'récupération' here is
          inconsistent with the established French Git terminology.
        - suggest-msgstr: "le rapatriement a mis à jour la tête de la branche
          actuelle.\\navance rapide de votre arbre de travail\\ndepuis le commit
          %s."

    22. "git bisect run [--reset-when-found[=<where>]] <cmd> [<arg>...]"
        - score: 2
        - description: Placeholder quality: '<où>' is an adverb, not a noun
          placeholder; use a noun such as '<endroit>' or '<emplacement>' for a
          parameter name.
        - suggest-msgstr: "git bisect run [--reset-when-found[=<endroit>]] <cmd>
          [<arg>...]"

    23. "git bisect start [--term-(bad|new)=<term-new>
          --term-(good|old)=<term-old>]\\n                 [--no-checkout]
          [--first-parent] [--reset-when-found[=<where>]] [<bad> [<good>...]]
          [--] [<pathspec>...]"
        - score: 2
        - description: Placeholder quality: '<où>' should be a noun placeholder
          (e.g. '<endroit>') and using bare adjectives '<mauvais>/<bon>' as
          placeholders is awkward; prefer '<mauvais-commit>'/'<bon-commit>' or
          keep the English terms in this synopsis.
        - suggest-msgstr: "git bisect start [--term-(bad|new)=<terme-nouveau>
          --term-(good|old)=<terme-ancien>]\\n                 [--no-checkout]
          [--first-parent] [--reset-when-found[=<endroit>]] [<mauvais-commit>
          [<bon-commit>...]] [--] [<spécificateur-de-chemin>...]"

    24. "git imap-send [-v] [-q] [--[no-]curl] [--[no-]draft] [(--folder|-f)
          <folder>] < <mbox>"
        - score: 2
        - description: Terminology: in IMAP contexts 'folder' corresponds to
          'dossier', not 'répertoire' (which is a filesystem directory).
        - suggest-msgstr: "git imap-send [-v] [-q] [--[no-]curl] [--[no-]draft]
          [(--folder|-f) <dossier>] < <mbox>"

    25. "pack-objects died of signal %d"
        - score: 2
        - description: Register: 'est mort' is colloquial for a process; in
          technical French a process is better described as 's'est terminé par le
          signal' or 'a reçu le signal'.
        - suggest-msgstr: "pack-objects s'est terminé par le signal %d"

    26. "populate the new working tree"
        - score: 2
        - description: Form/grammar: option help strings normally use the
          infinitive ('remplir'), not the gerund/noun 'remplissage'.
        - suggest-msgstr: "remplir le nouvel arbre de travail"

    27. "relocate_gitdir for submodule '%s' with more than one worktree not
          supported"
        - score: 2
        - description: Terminology: software features are usually 'pris en
          charge', not 'supporté', in French technical documentation.
        - suggest-msgstr: "relocate_gitdir pour le sous-module '%s' avec plus
          d'un arbre-de-travail n'est pas pris en charge"

    28. "remote-object-info does not support short oids, %d characters required"
        - score: 2
        - description: Technical orthography: 'OID' is an acronym and should be
          uppercase.
        - suggest-msgstr: "remote-object-info ne gère pas les OID courts, %d
          caractères requis"

    29. "unusable worktree destination '%s'"
        - score: 2
        - description: Word order: the natural French word order is 'destination
          d'arbre-de-travail' (destination of the worktree), not the English
          calque 'arbre-de-travail destination'.
        - suggest-msgstr: "destination d'arbre-de-travail '%s' inutilisable"

    30. "you have staged changes in your working tree\\nIf these changes are
          meant to be squashed into the previous commit, run:\\n\\n  git commit
          --amend %s\\n\\nIf they are meant to go into a new commit, run:\\n\\n
          git commit %s\\n\\nIn both cases, once you're done, continue
          with:\\n\\n  git rebase --continue\\n"
        - score: 2
        - description: Accuracy/fluency: 'meant to be squashed into' is weakened
          to 'ajoutées dans' (added into), losing the 'squash' meaning; 'une fois
          fini' is also slightly colloquial.
        - suggest-msgstr: "vous avez des modifications indexées dans votre arbre
          de travail.\\nSi elles sont destinées à être fusionnées dans le commit
          précédent, lancez :\\n\\n  git commit --amend %s\\n\\nSi elles sont
          destinées à aller dans un nouveau commit, lancez :\\n\\n  git commit
          %s\\n\\nDans les deux cas, une fois terminé, continuez avec :\\n\\n
          git rebase --continue\\n"

For full review details, see the report JSON file

