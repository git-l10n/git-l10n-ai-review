🔍 Review Report

  - Review score: 91/100
  - Total entries: 564
  - Perfect (no issue): 492
  - With issues: 72

  - Critical (score 0): 32
  - Major (score 1): 19
  - Minor (score 2): 21

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (score < 3)

    1. "(EXPERIMENTAL!) git replay ([--contained] --onto=<newbase> |
       --advance=<branch> | --revert=<branch>)\\n[--ref=<ref>]
       [--ref-action=<mode>] [--linearize] <revision-range>"
       - score: 0
       - description: Missing option in translated usage string: the
         [--linearize] flag is dropped, which misrepresents the command syntax
         and hides a real option from users.
       - suggest-msgstr: "(EXPERIMENTAL!) git replay ([--contained]
         --onto=<base-nova> | --advance=<branca> |
         --revert=<branca>)\\n[--ref=<referència>] [--ref-action=<mode>]
         [--linearize] <rang-revisions>"

    2. "<comment string>"
       - score: 0
       - description: Corrupted placeholder: should follow the glossary '<comment
         string> → <cadena-comentari>'. The current '<cadena-1G/' is meaningless
         and will confuse users.
       - suggest-msgstr: "<cadena-comentari>"

    3. "fsmonitor--daemon is not running"
       - score: 0
       - description: Incomplete translation: the predicate 'is not running' is
         missing. The sentence cuts off after 'no'.
       - suggest-msgstr: "fsmonitor--daemon no s'està executant"

    4. "git maintenance <subcommand> [<options>]"
       - score: 0
       - description: Missing placeholder: the '<subcommand>' argument is dropped
         from the usage string, which hides a required positional argument from
         users.
       - suggest-msgstr: "git maintenance <subcomandament> [<opcions>]"

    5. "git remote add [-t <branch>] [-m <master>] [-f] [--tags | --no-tags]
       [--mirror=<fetch|push>] <name> <url>"
       - score: 0
       - description: Corrupted placeholder: the '<url>' placeholder has been
         replaced by the stray character 'z', making the usage string incorrect.
       - suggest-msgstr: "git remote add [-t <branca>] [-m <master>] [-f] [--tags
         | --no-tags] [--mirror=<fetch|push>] <nom> <url>"

    6. "gitfile does not point to a valid repository: %s"
       - score: 0
       - description: Mistranslation: 'valid repository' is rendered as 'comissió
         vàlida' (valid commit). It should be 'repositori vàlid'.
       - suggest-msgstr: "el fitxer git no apunta a un repositori vàlid: «%s»"

    7. "object-info: expected %<PRIuMAX> attributes, got %<PRIuMAX>"
       - score: 0
       - description: Punctuation/style inconsistency: the source and the other
         object-info messages use a colon after 'object-info', but this
         translation uses parentheses. Minor, yet it breaks the uniform
         error-message style of the surrounding set.
       - suggest-msgstr: (empty)

    8. "object-info: expected OID: %s, got %s"
       - score: 0
       - description: The colon after 'object-info' is missing and the colon
         after 'OID' is replaced by 'i', altering the source structure ('expected
         OID: %s, got %s' → 's\'esperava l\'OID %s i s\'ha rebut %s'). Acceptable
         but less faithful to the source format.
       - suggest-msgstr: (empty)

    9. "path|tree-ish"
       - score: 0
       - description: Inconsistent translation of the usage-string token:
         'tree-ish' is translated to 'arbre-o-similar' while 'path' is left in
         English. The glossary maps 'path' to 'camí', so this should likely be
         'camí|arbre-o-similar'.
       - suggest-msgstr: (empty)

    10. "pretend that paths removed since <tree-ish> are still present"
        - score: 0
        - description: Mistranslation of 'since': rendered as 'després de'
          (after) instead of 'des de' (since/from). This inverts the semantic
          range of the option, telling the user that paths removed AFTER the
          tree-ish are still present, which is the opposite of the intended
          meaning.
        - suggest-msgstr: (empty)

    11. "print only branches whose upstream matches <branch> (repeatable)"
        - score: 0
        - description: Deviates from the glossary: 'upstream n.' is defined as
          'font', but the translation introduces 'branca amunt', which is not the
          established term and is even flagged by the translator's own comment.
        - suggest-msgstr: (empty)

    12. "reading from '%s' beyond a symbolic link"
        - score: 0
        - description: Spelling/verb error: 'es llig' is the verb 'lligar' (to
          tie/bind) or a non-standard regionalism. The correct Catalan form for
          the gerund/participle of 'llegir' (to read) in this impersonal
          construction is 'es llegeix'.
        - suggest-msgstr: (empty)

    13. "reading patches from stdin/tty..."
        - score: 0
        - description: Same verb error as the previous entry: 'es lligen' should
          be 'es llegeixen'. 'Llig/llegen' is not standard Catalan for reading.
        - suggest-msgstr: (empty)

    14. "reading remote from \\\"%s/%s\\\", which is nominated for
          removal.\\n\\nIf you still use the \\\"remotes/\\\" directory it is
          recommended to\\nmigrate to config-based remotes:\\n\\n\\tgit remote
          rename %s %s\\n\\nIf you cannot, please let us know why you still need
          to use it by\\nsending an e-mail to <git@vger.kernel.org>."
        - score: 0
        - description: 'please' is translated as 'per favor', which is
          Spanish-influenced; standard Catalan polite request is 'si us plau'.
          Also 'tot enviant correu electrònic a' is slightly awkward; better
          would be 'enviant-nos un correu electrònic a'.
        - suggest-msgstr: (empty)

    15. "rebase onto given branch instead of upstream"
        - score: 0
        - description: 'rebase onto' is rendered as 'fes un «rebase» en la
          branca', but 'en' does not convey the 'onto' relationship. In Catalan,
          'rebase onto X' is normally expressed with 'sobre' ('fes un rebase
          sobre la branca donada').
        - suggest-msgstr: (empty)

    16. "refusing to %s notes in %s (outside of refs/notes/)"
        - score: 0
        - description: The placeholder %s is documented to be replaced by a git
          notes command verb such as 'add', 'merge', 'remove'. The structure 'es
          refusa fer %s de les notes' produces ungrammatical Catalan, e.g. 'es
          refusa fer add de les notes'. It needs a construction that accepts an
          English command name, e.g. 'es refusa aplicar l\'ordre «%s» a les notes
          en %s'.
        - suggest-msgstr: (empty)

    17. "refusing to update ref with bad name '%s'"
        - score: 0
        - description: The verb 'update' is dropped: 'es refusa la referència amb
          nom malmès' reads as 'the reference with a bad name is refused', not
          'refusing to update the ref'. Should be 'es refusa actualitzar la
          referència amb un nom malmès «%s»'.
        - suggest-msgstr: (empty)

    18. "refusing to update reflog with bad name '%s'"
        - score: 0
        - description: Same omission as the previous entry: missing
          'actualitzar'. The current text says the reflog is refused, not that
          updating it is refused. Should be 'es refusa actualitzar el reflog amb
          el nom incorrecte «%s»'.
        - suggest-msgstr: (empty)

    19. "replacing invalid signature for commit '%.100s...'\\n  allegedly by %s"
        - score: 0
        - description: Critical inconsistency with the adjacent, nearly identical
          message ('replacing invalid signature for commit \'%.*s\'\n  allegedly
          by %s'), which correctly uses 'es reemplaça' (replacing). This variant
          unexpectedly switches to 's\'elimina' (removes/deletes), describing a
          different action for the same error condition.
        - suggest-msgstr: (empty)

    20. "second guess 'git checkout <no-such-branch>' (default)"
        - score: 0
        - description: 'second guess' is translated very literally as 'segona
          deducció'. While understandable in context, a more natural Catalan
          rendering would be something like 'segona suposició' or 'reconsidera',
          because 'second guess' implies doubt/reconsideration rather than
          deduction.
        - suggest-msgstr: (empty)

    21. "second guess 'git switch <no-such-branch>'"
        - score: 0
        - description: Same as the previous entry: 'segona deducció' is an overly
          literal rendering of 'second guess'.
        - suggest-msgstr: (empty)

    22. "skipping credential lookup for key: credential.%s"
        - score: 0
        - description: Minor convention point: 'per una clau' is acceptable, but
          the file header explicitly states it follows the Valencian 'per / per
          a' convention. Most other strings use 'per a' before a noun phrase in
          this file; using 'per a una clau' would be more consistent with that
          declared convention.
        - suggest-msgstr: (empty)

    23. "trying to write non-commit object %s to branch '%s'"
        - score: 0
        - description: Awkward phrasing: 'un objecte no de comissió' is not
          idiomatic. Prefer 'un objecte que no és de comissió' or 'un objecte no
          comissió'.
        - suggest-msgstr: (empty)

    24. "trying to write ref '%s' with nonexistent object %s"
        - score: 0
        - description: Awkward word order: 'l\'objecte que no existeix %s' places
          the relative clause before the placeholder, making it sound as if the
          existence clause modifies something other than %s. Better: 'l\'objecte
          %s, que no existeix' or 'l\'objecte inexistent %s'.
        - suggest-msgstr: (empty)

    25. "trying to write reflog for '%s' with incomplete values"
        - score: 0
        - description: Terminology inconsistency: 'reflog' is translated here as
          'registre de referències', while in the nearby message 'refusing to
          update reflog with bad name \'%s\'' it is left as 'reflog'. The
          glossary does not define 'reflog', so either form is acceptable, but
          the file should pick one and use it consistently.
        - suggest-msgstr: (empty)

    26. "unable to get git directory"
        - score: 0
        - description: Inconsistent auxiliary verb with the surrounding 'unable
          to' strings, which mostly use the perfect tense 'no s\'ha pogut'. This
          one uses present 'no es pot', creating a stylistic mismatch.
        - suggest-msgstr: (empty)

    27. "unable to load pack: '%s', disabling pack-reuse"
        - score: 0
        - description: Orthography error: 'es inhabilita' should be
          's\'inhabilita' (the reflexive pronoun 'es' must elide before a vowel:
          s\'+inhabilita). This produces an ungrammatical Catalan construction.
        - suggest-msgstr: (empty)

    28. "unable to migrate temporary objects"
        - score: 0
        - description: Same auxiliary-verb inconsistency: 'no es poden' instead
          of the more common 'no s\'han pogut'.
        - suggest-msgstr: (empty)

    29. "unrecognized fetch.followRemoteHEAD value '%s' ignored"
        - score: 0
        - description: Slightly unnatural word order: 'el valor \u00ab%s\u00bb no
          reconegut de fetch.followRemoteHEAD' reads better as 'el valor no
          reconegut \u00ab%s\u00bb de fetch.followRemoteHEAD' or 'el valor
          \u00ab%s\u00bb de fetch.followRemoteHEAD no reconegut'.
        - suggest-msgstr: (empty)

    30. "use patterns in <file> instead of the current ones."
        - score: 0
        - description: Inconsistent imperative register: this usage string uses
          the singular informal 'utilitza', while many sibling usage strings
          (e.g. 'useu \u003cnom\u003e...') use the plural/formal 'useu'. Prefer a
          consistent register for command-line help strings.
        - suggest-msgstr: (empty)

    31. "use the merge-base of upstream and branch as the current base"
        - score: 0
        - description: Same register inconsistency as the previous entry: 'usa'
          (singular informal) instead of the more consistent 'useu'
          (plural/formal).
        - suggest-msgstr: (empty)

    32. "write some responses to <fd> instead of stdout"
        - score: 0
        - description: Missing contraction: 'en lloc de a' should be 'en lloc
          d\'a' (contraction of 'de' + 'a' before a vowel).
        - suggest-msgstr: (empty)

    33. "%s...%s: multiple merge bases, using %s"
        - score: 1
        - description: Typo: 's'utlilitza' contains an extra 'l'; should be
          's'utilitza'.
        - suggest-msgstr: "%s...%s: múltiples bases de fusió, s'utilitza %s"

    34. "'%s' is not a valid branch or pattern"
        - score: 1
        - description: Missing diacritic: 'valida' should be 'vàlida' to match
          the masculine 'vàlid' in the second half and standard Catalan
          orthography.
        - suggest-msgstr: "«%s» no és una branca vàlida ni un patró vàlid"

    35. "--drop-filtered cannot be used while another operation (merge, rebase,
          am, cherry-pick, revert, or bisect) is in progress"
        - score: 1
        - description: Garbled word order: 'mentre una s'executa una altra' is
          ungrammatical. Should be 'mentre s'executa una altra operació' or
          'mentre una altra operació està en curs'.
        - suggest-msgstr: "no es pot usar --drop-filtered mentre s'executa una
          altra operació (merge, rebase, am, cherry-pick, revert, or bisect)"

    36. "Fetching submodule %s%s at commit %s\\n"
        - score: 1
        - description: Grammar: in Catalan location 'at commit X' should be 'a la
          comissió', not 'en la comissió'.
        - suggest-msgstr: "Obtenció del submòdul %s%s a la comissió %s en curs\\n"

    37. "Note: switching to '%s'.\\n\\nYou are in 'detached HEAD' state. You can
          look around, make experimental\\nchanges and commit them, and you can
          discard any commits you make in this\\nstate without impacting any
          branches by switching back to a branch.\\n\\nIf you want to create a
          new branch to retain commits you create, you may\\ndo so (now or later)
          by using -c with the switch command. Example:\\n\\n  git switch -c
          <new-branch-name>\\n\\nOr undo this operation with:\\n\\n  git switch
          -\\n\\nTurn off this advice by setting config variable
          advice.detachedHead to false\\n\\n"
        - score: 1
        - description: Grammar/typo: 'poder fer-ho' is an infinitive where the
          finite verb 'podeu fer-ho' is required ('you may do so').
        - suggest-msgstr: "Avís: es canvia a «%s».\\n\\nEsteu en un estat de
          «HEAD separat». Podeu donar un cop d'ull, fer canvis\\nexperimentals i
          cometre'ls. Podeu descartar qualsevol comissió que feu\\nen aquest
          estat, sense impactar a cap branca, tornant a una branca.\\n\\nSi voleu
          crear una branca nova per a conservar les comissions que creeu,\\npodeu
          fer-ho (ara o més tard) usant -c amb l'ordre switch. Exemple:\\n\\n
          git switch -c <nom-de-branca-nova>\\n\\nO desfer aquesta operació
          amb:\\n\\n  git switch -\\n\\nDesactiveu aquest consell configurant la
          variable advice.detachedHead a «false»\\n\\n"

    38. "Using '%s' as the name for the initial branch since Git 3.0.\\nIf you
          expected Git to create 'master', the just-created\\nbranch can be
          renamed via this command:\\n\\n\\tgit branch -m master\\n"
        - score: 1
        - description: Duplicate article: 'de la la branca' should be 'de la
          branca'.
        - suggest-msgstr: "S'usa «%s» com a nom de la branca inicial des de Git
          3.0.\\nSi esperàveu que Git crearia 'master', es pot canviar el
          nom\\nde la branca que s'acaba de crear amb l'ordre:\\n\\n\\tgit branch
          -m master\\n"

    39. "Warning: Could not retrieve Message-ID from server response.\\n"
        - score: 1
        - description: Missing elision: before a vowel-starting word, 'el
          identificador' must be 'l'identificador' in Catalan.
        - suggest-msgstr: "Avís: no s'ha pogut recuperar l'identificador de
          missatge de la resposta del servidor.\\n"

    40. "dump edge commits to <file>"
        - score: 1
        - description: Mistranslation: 'edge commits' (comissions de
          vora/frontera) is rendered as 'marques' (marks), which is the
          translation of the next entry 'dump marks'. This mislabels the
          command's behaviour.
        - suggest-msgstr: "bolca les comissions de vora a <fitxer>"

    41. "failed to get upstream, if you want to record base commit
          automatically,\\nplease use git branch --set-upstream-to to track a
          remote branch.\\nOr you could specify base commit by
          --base=<base-commit-id> manually"
        - score: 1
        - description: Missing diacritic in placeholder: 'comissio' should be
          'comissió'. Also consider following the parameter convention with
          '<id-comissió-base>'.
        - suggest-msgstr: "no s'ha pogut obtenir la font. Si voleu registrar la
          comissió base\\nautomàticament, useu git branch --set-upstream-to per a
          seguir una\\nbranca remota. També podeu especificar la comissió base
          amb --base=<id-comissió-base> manualment"

    42. "filter_oidset: only blob:limit filters are supported"
        - score: 1
        - description: Duplicate word: 'filters' appears twice. Remove the
          trailing English duplicate.
        - suggest-msgstr: "filter_oidset: només s'admeten filtres blob:limit"

    43. "find the color configured: slot [<default>]"
        - score: 1
        - description: Corrupted placeholder syntax: the source uses single angle
          brackets '[<default>]', but the translation doubles them into
          '<<valor-per-defecte>>', which looks like a quotation mark and breaks
          the parameter convention.
        - suggest-msgstr: "troba el color configurat: slot [<valor-per-defecte>]"

    44. "git cat-file (--textconv | --filters)\\n
          [<rev>:<path|tree-ish> | --path=<path|tree-ish> <rev>]"
        - score: 1
        - description: Inconsistent parameter translation: the second '<rev>' is
          left untranslated while the first is rendered as '<revisió>'.
        - suggest-msgstr: "git cat-file (--textconv | --filters)\\n
          [<revisió>:<camí|arbre-o-similar> | --path=<camí|arbre-o-similar>
          <revisió>]"

    45. "git cherry [-v] [<upstream> [<head> [<limit>]]]"
        - score: 1
        - description: Corrupted placeholder: '<limit>' is missing its name,
          showing empty angle brackets '<>'. It should be '<límit>' per the
          glossary.
        - suggest-msgstr: "git cherry [-v] [<amunt> [<cap> [<límit>]]]"

    46. "git init [-q | --quiet] [--bare] [--template=<template-directory>]\\n
          [--separate-git-dir <git-dir>] [--object-format=<format>]\\n
          [--ref-format=<format>]\\n         [-b <branch-name> |
          --initial-branch=<branch-name>]\\n         [--shared[=<permissions>]]
          [<directory>]"
        - score: 1
        - description: Untranslated placeholders: '<template-directory>' and
          '<branch-name>' should follow the glossary as '<directori-plantilla>'
          and '<nom-branca>'.
        - suggest-msgstr: "git init [-q | --quiet] [--bare]
          [--template=<directori-plantilla>]\\n         [--separate-git-dir
          <directori-git>] [--object-format=<format>]\\n
          [--ref-format=<format>]\\n         [-b <nom-branca> |
          --initial-branch=<nom-branca>]\\n         [--shared[=<permissions>]]
          [<directori>]"

    47. "git rebase [-i] [options] [--exec <cmd>] [--onto <newbase> |
          --keep-base] [<upstream> [<branch>]]"
        - score: 1
        - description: Untranslated placeholders in usage string: '[options]'
          should be '[<opcions>]' and '<newbase>' should be '<base-nova>' per the
          glossary.
        - suggest-msgstr: "git rebase [-i] [<opcions>] [--exec <ordre>] [--onto
          <base-nova> | --keep-base] [<amunt> [<branca>]]"

    48. "git reflog expire [--expire=<time>] [--expire-unreachable=<time>]\\n
          [--rewrite] [--updateref] [--stale-fix]\\n                  [--dry-run
          | -n] [--verbose] [--all [--single-worktree] | <refs>...]"
        - score: 1
        - description: Truncated placeholder: '<referèn>...' is cut off; it
          should be '<referències>...'.
        - suggest-msgstr: "git reflog expire [--expire=<time>]
          [--expire-unreachable=<time>]\\n                  [--rewrite]
          [--updateref] [--stale-fix]\\n                  [--dry-run | -n]
          [--verbose] [--all [--single-worktree] | <referències>...]"

    49. "git remote set-url [--push] <name> <newurl> [<oldurl>]"
        - score: 1
        - description: Spurious leading '<' character: the usage string begins
          with '<git remote set-url...' instead of 'git remote set-url...'.
        - suggest-msgstr: "git remote set-url [--push] <nom> <url-nou>
          [<url-antic>]"

    50. "must supply valid remote when using remote-object-info"
        - score: 1
        - description: Mistranslation: 'valid remote' is rendered as 'objecte
          remot vàlid' (valid remote object). The source asks for a valid remote,
          not a remote object. It should be 'un remot vàlid'.
        - suggest-msgstr: "cal subministrar un remot vàlid en utilitzar
          remote-object-info"

    51. "not deleting branch '%s' that is not yet merged to\\n         '%s', even
          though it is merged to HEAD"
        - score: 1
        - description: Typo: 'suprim,eix' contains a spurious comma. It should be
          'suprimeix'.
        - suggest-msgstr: "no se suprimeix la branca «%s» que encara no s'ha
          fusionat a\\n         «%s», encara que s'hagi fusionat a HEAD"

    52. "* Ignoring funny ref '%s' locally"
        - score: 2
        - description: Number mismatch: source is singular ('funny ref'), but the
          Catalan translation pluralizes it ('les referències'). Prefer singular
          'S'ignora la referència' unless the codebase consistently iterates over
          multiple refs here.
        - suggest-msgstr: "* S'ignora la referència «%s» localment"

    53. "--drop-filtered requires a promisor remote"
        - score: 2
        - description: Terminology awkwardness: 'remot garant' is grammatically
          odd in Catalan ('garant' is primarily a noun). The glossary maps
          'promisor adj.' to 'garant', but the noun phrase 'promisor remote'
          would read more naturally as 'remot promissor' or left as the technical
          term.
        - suggest-msgstr: "--drop-filtered requereix un remot promissor"

    54. "Auto-creating promisor remote '%s' for URL '%s'\\n"
        - score: 2
        - description: Same terminology issue as the related error message:
          'remot garant' is awkward; consider 'remot promissor' for the noun
          phrase.
        - suggest-msgstr: "Creant automàticament el remot promissor «%s» per a
          l'URL «%s»\\n"

    55. "Falling back to direct application...\\n"
        - score: 2
        - description: Terminology/fluency: 'Replegament' (folding/collapsing)
          does not convey 'falling back' well. Prefer 'Es recau a...' or 'Es
          recorre a...' or 'Retrocedint a...'.
        - suggest-msgstr: "Es recau a l'aplicació directa...\\n"

    56. "If you meant to create a worktree containing a new unborn
          branch\\n(branch with no commits) for this repository, you can do
          so\\nusing the --orphan flag:\\n\\n    git worktree add --orphan %s\\n"
        - score: 2
        - description: Word order: 'branca no nascuda nova' is awkward; adjective
          order should be 'branca nova no nascuda'.
        - suggest-msgstr: "Si voleu crear un arbre de treball que contingui una
          branca nova no nascuda\\n(branca sense comissions) per a aquest
          repositori, podeu fer-ho\\ntot utilitzant l'argument --orphan:\\n\\n
          git worktree add --orphan %s\\n"

    57. "If you meant to create a worktree containing a new unborn
          branch\\n(branch with no commits) for this repository, you can do
          so\\nusing the --orphan flag:\\n\\n    git worktree add --orphan -b %s
          %s\\n"
        - score: 2
        - description: Same word-order issue as the sibling entry: 'branca no
          nascuda nova' should be 'branca nova no nascuda'.
        - suggest-msgstr: "Si voleu crear un arbre de treball que contingui una
          branca nova no nascuda\\n(branca sense comissions) per a aquest
          repositori, podeu fer-ho\\ntot utilitzant l'argument --orphan:\\n\\n
          git worktree add --orphan -b %s %s\\n"

    58. "Marking %s as complete"
        - score: 2
        - description: Gender agreement risk: 'complet' is masculine. Since %s
          can refer to feminine nouns (e.g., objecte is masculine, but
          commit/comissió is feminine), the adjective may not agree. Use a
          gender-safe participle such as 'com a completat' or rephrase to avoid
          agreement.
        - suggest-msgstr: "Es marca %s com a completat"

    59. "Please enter the commit message for your changes. Lines starting\\nwith
          '%s' will be kept; you may remove them yourself if you want to.\\nAn
          empty message aborts the commit.\\n"
        - score: 2
        - description: Formatting: the translated line ends with a trailing space
          before the line break ('eliminar-les \n'), which is unnecessary and can
          affect displayed output.
        - suggest-msgstr: "Introduïu el missatge de comissió dels vostres
          canvis.\\nEs mantindran les línies que comencin amb «%s»; podeu
          eliminar-les\\nvosaltres mateixos si voleu. Un missatge buit interromp
          la comissió.\\n"

    60. "Preparing worktree (detached HEAD %s)"
        - score: 2
        - description: Word order: 'HEAD %s separat' is less natural than 'HEAD
          separat %s' for 'detached HEAD at %s'.
        - suggest-msgstr: "Preparació de l'arbre de treball en curs (HEAD separat
          %s)"

    61. "\\nTo have this happen automatically for branches without a
          tracking\\nupstream, see 'push.autoSetupRemote' in 'git help
          config'.\\n"
        - score: 2
        - description: Dialectal verb form: 'passe' is the Valencian subjunctive;
          standard Catalan would prefer 'passi' or 'pugui passar' unless the team
          explicitly adopts Valencian forms beyond the documented 'per / per a'
          convention.
        - suggest-msgstr: "\\nPerquè això passi automàticament en les branques
          que no tenen una\\nfont de seguiment, vegeu «push.autoSetupRemote» a
          «git help config».\\n"

    62. "could not look up configuration '%s'. Assuming this repository is its
          own authoritative upstream."
        - score: 2
        - description: Dialectal possessive: 'seua' is Valencian; the rest of the
          file uses central Catalan 'seva'. Prefer 'la seva font de referència'
          for consistency.
        - suggest-msgstr: "no s'ha pogut trobar la configuració «%s». S'assumeix
          que aquest repositori és la seva font de referència."

    63. "could not spawn pack-objects"
        - score: 2
        - description: Terminology/fluency: 'engendrar' is too
          biological/literary for 'spawn' in a computing context. Prefer
          'generar', 'crear', or 'iniciar'.
        - suggest-msgstr: "no s'ha pogut generar el pack-objects"

    64. "couldn't normalize advertised url '%s', ignoring this remote"
        - score: 2
        - description: Inconsistency: the sibling message uses 'aquest remot';
          this one uses 'aquest element remot'. Use the same term for the same
          concept.
        - suggest-msgstr: "no s'ha pogut normalitzar l'URL anunciat «%s»;
          s'ignora aquest remot"

    65. "display some basic statistics (objects, packfiles and memory)"
        - score: 2
        - description: Inconsistent imperative mood: most option descriptions in
          this file use the third-person singular imperative ('mostra',
          'inhabilita'); this infinitive ('mostrar') breaks the pattern.
        - suggest-msgstr: "mostra algunes estadístiques bàsiques (objectes,
          fitxers de paquet i memòria)"

    66. "exporting %<PRIuMAX> signature(s) for commit %s"
        - score: 2
        - description: Awkward plural form: 'signatura/es' is not standard
          Catalan. Use proper plural forms 'signatura' / 'signatures'.
        - suggest-msgstr: [0]="exportació de %<PRIuMAX> signatura per a la
          comissió %s en curs", [1]="exportació de %<PRIuMAX> signatures per a la
          comissió %s en curs"

    67. "git bisect start [--term-(bad|new)=<term-new>
          --term-(good|old)=<term-old>]\\n                 [--no-checkout]
          [--first-parent] [--reset-when-found[=<where>]] [<bad> [<good>...]]
          [--] [<pathspec>...]"
        - score: 2
        - description: Ambiguous positional argument names: translating the
          literal terms '<bad>' and '<good>' as '<dolent>' and '<bo>' is
          misleading because these are user-supplied commit arguments, not the
          customized term names. Use more descriptive placeholders such as
          '<comissió-dolenta>' / '<comissió-bona>' or keep the English terms.
        - suggest-msgstr: "git bisect start [--term-(bad|new)=<terme-nou>
          --term-(good|old)=<terme-antic>]\\n                 [--no-checkout]
          [--first-parent] [--reset-when-found[=<on>]] [<comissió-dolenta>
          [<comissió-bona>...]] [--] [<especificació-camí>...]"

    68. "git repack [-a] [-A] [-d] [-f] [-F] [-l] [-n] [-q] [-b]
          [-m]\\n[--window=<n>] [--depth=<n>] [--threads=<n>]
          [--keep-pack=<pack-name>]\\n[--write-midx[=<mode>]]
          [--name-hash-version=<n>] [--path-walk]\\n[--filter=<filter-spec>]
          [--drop-filtered [--dry-run]]"
        - score: 2
        - description: Missing space between options:
          '[--filter=<especificació-filtre>][--drop-filtered' should have a space
          before '[--drop-filtered'.
        - suggest-msgstr: "git repack [-a] [-A] [-d] [-f] [-F] [-l] [-n] [-q]
          [-b] [-m]\\n[--window=<n>] [--depth=<n>] [--threads=<n>]
          [--keep-pack=<nom-paquet>]\\n[--write-midx[=<mode>]]
          [--name-hash-version=<n>]
          [--path-walk]\\n[--filter=<especificació-filtre>] [--drop-filtered
          [--dry-run]]"

    69. "import marks from <file> if it exists"
        - score: 2
        - description: Missing article: inconsistent with the sibling entry
          'import marks from <file>' which correctly uses 'les marques'. Add the
          definite article for consistency.
        - suggest-msgstr: "importa les marques de <fitxer> si existeix"

    70. "invalid object ID: '%s'"
        - score: 2
        - description: Word order: in Catalan, the adjective normally follows the
          noun phrase, so 'ID d'objecte invàlid' reads more naturally than 'ID
          invàlid d'objecte'.
        - suggest-msgstr: "ID d'objecte invàlid: «%s»"

    71. "make first mail a reply to <message-id>"
        - score: 2
        - description: Parameter convention mismatch: the glossary maps
          '<message-id>' to '<id-de missatge>' (with a space). Use the glossary
          form for consistency.
        - suggest-msgstr: "fes que el primer missatge sigui una resposta a <id-de
          missatge>"

    72. "not sending a push certificate since the receiving end does not support
          --signed push"
        - score: 2
        - description: Awkward phrasing: 'pujar --signed' is not idiomatic.
          Prefer 'una pujada --signed' or 'pujades amb --signed'.
        - suggest-msgstr: "no s'envia un certificat de pujada perquè la
          destinació receptora no admet una pujada --signed"

For full review details, see the report JSON file

