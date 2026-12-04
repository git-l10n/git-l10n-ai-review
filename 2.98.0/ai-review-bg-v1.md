🔍 Review Report

  - Review file: po/bg.po
  - Review range: 417d49fce2fe06cbe57d5e81f450873548de69aa~..417d49fce2fe06cbe57
    d5e81f450873548de69aa
  - Base commit: 566b6997dd47 (417d49fce2fe06cbe57d5e81f450873548de69aa~)
  - Head commit: 417d49fce2fe
  - Commits: 1
    - 417d49fce2fe l10n: bg.po: Updated Bulgarian translation (6552t)

  - Review score: 94/100
  - Total entries: 346
  - Perfect (no issue): 305
  - With issues: 41

  - Critical (P0): 0
  - Major (P1): 18
  - Minor (P2): 23

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. Conditional "integrate" was turned into an imperative "merge". Shown when
     the local branch and its upstream have diverged. Source: (use "git pull %s
     %s" if you want to integrate the remote branch with yours). "Integrate" is
     deliberate: `git pull` may merge or rebase. Translation: слейте
     отдалечения клон в локалния чрез „git pull %s %s". "слейте" means "merge"
     (imperative), "if you want" is omitted, and the operation is specifically
     a merge into the local branch.
     - `severity: P1`
     - `msgid: "  (use \\\"git pull %s %s\\\" if you want to integrate the remote branch with yours)\\n"`
     - `msgstr: "  (слейте отдалечения клон в локалния чрез „git pull %s %s“)\\n"`
     - `suggest_msgstr: "  (ако искате да внесете отдалечения клон във вашия, използвайте „git pull %s %s“)\\n"`

  2. The metavar for -B/--break-rewrites explains <m> backwards. Source:
     <n>[/<m>]. Translation:
     МИНИМАЛЕН_%_ПРОМЯНА_ЗА_ИЗТОЧНИК[/МАКСИМАЛЕН_%_ПРОМЯНА_ЗА_ЗАМЯНА], i.e.
     "MINIMUM_%_CHANGE_FOR_SOURCE[/MAXIMUM_%_CHANGE_FOR_REPLACEMENT]". <n> as
     the minimum change for a rename source matches the manual. <m> is not a
     maximum and is not about the replacement file: it is the break threshold
     (default 60%). Git splits the change into a deletion plus a creation when
     at least that fraction of the original is gone; -B/70% requires that less
     than 30% of the original remain.
     - `severity: P1`
     - `msgid: "<n>[/<m>]"`
     - `msgstr: "МИНИМАЛЕН_%_ПРОМЯНА_ЗА_ИЗТОЧНИК[/МАКСИМАЛЕН_%_ПРОМЯНА_ЗА_ЗАМЯНА]"`
     - `suggest_msgstr: "МИНИМАЛЕН_%_ПРОМЯНА_ЗА_ИЗТОЧНИК[/МИНИМАЛЕН_%_ЗА_ПЪЛНО_ПРЕНАПИСВАНЕ]"`

  3. Counterfactual fatal error translated as something that will happen.
     Source: CRLF would be replaced by LF in %s. Git dies when the conversion
     would irreversibly replace CRLF with LF, so the replacement does not take
     place. Translation: всяка последователност от знаци „CRLF“ ще се заменѝ с
     „LF“ в „%s". "ще се заменѝ" means "will be replaced". The translation also
     adds "всяка последователност от знаци" ("every character sequence"), which
     the source does not say.
     - `severity: P1`
     - `msgid: "CRLF would be replaced by LF in %s"`
     - `msgstr: "всяка последователност от знаци „CRLF“ ще се заменѝ с „LF“ в „%s“."`
     - `suggest_msgstr: "в „%s“ знаците „CRLF“ биха се заменили с „LF“."`

  4. The hint is no longer the source question. Source: Did you forget to 'git
     add'? Shown when a stash pathspec matches nothing because those paths are
     not in the index. Translation: Пробвайте да използвате / git add. That
     means "Try using git add". It drops "did you forget" and adds "try"
     ("Пробвайте").
     - `severity: P1`
     - `msgid: "Did you forget to 'git add'?"`
     - `msgstr: "Пробвайте да използвате\\n\\n    git add"`
     - `suggest_msgstr: "Да не би да забравихте:\\n\\n    git add"`

  5. The instruction is reversed. Source: See "git help gc" for manual
     housekeeping. This is printed after automatic garbage collection and
     points the user at `git help gc` for housekeeping done by hand.
     Translation: Погледнете ръководството за повече информация как да
     изпълните: followed by `git help gc`. That means "Look at the manual for
     more information on how to run git help gc". Here "manual" modifies
     "housekeeping"; it does not mean "the manual", and the user is not being
     told how to invoke the help command.
     - `severity: P1`
     - `msgid: "See \\\"git help gc\\\" for manual housekeeping.\\n"`
     - `msgstr: "Погледнете ръководството за повече информация как да изпълните:\\n\\n    git help gc\\n"`
     - `suggest_msgstr: "За ръчна поддръжка вижте:\\n\\n    git help gc\\n"`

  6. Dry-run wording is stated as a future fact. Source: Would delete branch %s
     (was %s). Printed only for `git branch -d --dry-run`; the real deletion
     uses a separate "Deleted branch" message. Translation: Клонът „%s“ ще се
     изтрие (той бе „%s“). "ще се изтрие" means "will be deleted", so a dry run
     reads as a deletion that is going to happen. Use a conditional such as "би
     се изтрил" ("would be deleted").
     - `severity: P1`
     - `msgid: "Would delete branch %s (was %s).\\n"`
     - `msgstr: "Клонът „%s“ ще се изтрие (той бе „%s“).\\n"`
     - `suggest_msgstr: "Клонът „%s“ би се изтрил (той бе „%s“).\\n"`

  7. Same dry-run mismatch as the local-branch message. Source: Would delete
     remote-tracking branch %s (was %s). Translation: Следящият клон „%s“ ще се
     изтрие (той бе „%s“). "ще се изтрие" means "will be deleted". "Следящият
     клон" correctly renders "remote-tracking branch"; only the verb mood is
     wrong. Use a conditional such as "би се изтрил".
     - `severity: P1`
     - `msgid: "Would delete remote-tracking branch %s (was %s).\\n"`
     - `msgstr: "Следящият клон „%s“ ще се изтрие (той бе „%s“).\\n"`
     - `suggest_msgstr: "Следящият клон „%s“ би се изтрил (той бе „%s“).\\n"`

  8. "Added" is translated as a checkout, and the reason clones fail is
     rewritten. This is the `git add` warning for an embedded repository.
     Source starts: You've added another git repository inside your current
     repository. Translation: Изтеглили сте допълнително хранилище в текущото.
     In this file "изтеглям" is checkout; "Изтеглили сте" means "You have
     checked out". The user added a repository with `git add`. Source then says
     clones of the outer repository will not contain the embedded contents and
     will not know how to obtain them. Translation: Когато клонирате
     обхващащото хранилище няма да получите вграденото, защото външното
     хранилище няма представа за вътрешното. That means "When you clone the
     superproject you will not get the embedded one, because the outer
     repository is unaware of the inner one." It narrows "clones" to the
     current user and replaces "will not know how to obtain it" with a
     different cause. "If you meant to add a submodule" is also flattened to
     "За да добавите подмодул" ("In order to add a submodule").
     - `severity: P1`
     - `msgid: "You've added another git repository inside your current repository.\\nClones of the outer repository will not contain the contents of\\nthe embedded repository and will not know how to obtain it.\\nIf you meant to add a submodule, use:\\n\\n\\tgit submodule add <url> %s\\n\\nIf you added this path by mistake, you can remove it from the\\nindex with:\\n\\n\\tgit rm --cached %s\\n\\nSee \\\"git help submodule\\\" for more information."`
     - `msgstr: "Изтеглили сте допълнително хранилище в текущото.  Когато клонирате обхващащото\\nхранилище няма да получите вграденото, защото външното хранилище няма представа\\nза вътрешното.  За да добавите подмодул, изпълнете:\\n\\n    git submodule add АДРЕС %s\\n\\nАко добавянето е грешка, може да го извадите от индекса с командата:\\n\\n    git rm --cached %s\\n\\nЗа повече информация погледнете:\\n\\n    git help submodule"`
     - `suggest_msgstr: "Добавили сте друго хранилище на Git вътре в текущото.\\nКлонингите на външното хранилище няма да съдържат файловете от\\nвграденото и няма да знаят как да ги получат.\\nАко сте искали да добавите подмодул, изпълнете:\\n\\n    git submodule add АДРЕС %s\\n\\nАко сте добавили този път по погрешка, може да го извадите от индекса с командата:\\n\\n    git rm --cached %s\\n\\nЗа повече информация погледнете:\\n\\n    git help submodule"`

  9. "Payload" is translated as the contents of the stored objects. Source:
     attempt to reinitialize repository with different object storage payload.
     `git init` of an existing repository dies when the object-storage URI
     payload changes. The payload is the part after "://" in values such as
     `extensions.objectstorage` (`format://payload`), not the data stored in
     the objects. Translation: опит за зануляване на хранилището и
     инициализиране с различно съдържание за съхранените обекти. "различно
     съдържание за съхранените обекти" means "different content for the stored
     objects", which reads as a change to object data. The sibling message
     about "object storage format" correctly uses "формат".
     - `severity: P1`
     - `msgid: "attempt to reinitialize repository with different object storage payload"`
     - `msgstr: "опит за зануляване на хранилището и инициализиране с различно съдържание за съхранените обекти"`
     - `suggest_msgstr: "опит за зануляване на хранилището и инициализиране с различен payload за съхранението на обектите"`

  10. Same payload/content mix-up for references. Source: attempt to
      reinitialize repository with different reference storage payload. The
      payload is the part after "://" in `extensions.refstorage`, not the
      contents of the refs. Translation: опит за зануляване на хранилището и
      инициализиране с различно съдържание за съхранените указатели. "различно
      съдържание за съхранените указатели" means "different content for the
      stored references".
      - `severity: P1`
      - `msgid: "attempt to reinitialize repository with different reference storage payload"`
      - `msgstr: "опит за зануляване на хранилището и инициализиране с различно съдържание за съхранените указатели"`
      - `suggest_msgstr: "опит за зануляване на хранилището и инициализиране с различен payload за съхранението на указателите"`

  11. "Drop" an object is translated as deleting a path. Source: cannot drop
      '%s' (%s): it is referenced by the current index. `git repack` refuses to
      drop a blob from the pack when the index still points at it. The first %s
      is the path and the second is the object id. Translation: „%s“ (%s) не
      може да се изтрие: индексът сочи към него. "не може да се изтрие" means
      "cannot be deleted". With a path in the first placeholder, that reads as
      a refusal to delete the file. "Drop" here omits the blob from the pack;
      the file stays. "the current index" is also shortened to "индексът" ("the
      index").
      - `severity: P1`
      - `msgid: "cannot drop '%s' (%s): it is referenced by the current index"`
      - `msgstr: "„%s“ (%s) не може да се изтрие: индексът сочи към него"`
      - `suggest_msgstr: "„%s“ (%s) не може да се изхвърли от пакета: текущият индекс сочи към него"`

  12. "Would" is stated as a future fact, but the command aborts so the
      overwrite does not happen. Source: dropping this commit would overwrite
      local changes; aborting. `git history drop` stops before updating refs
      when a dry-run update of the worktree would clobber local changes.
      Translation: премахването на това подаване ще презапише локалните
      промѐни, действието се преустановява. "ще презапише" means "will
      overwrite". Use a conditional such as "би презаписало" ("would
      overwrite").
      - `severity: P1`
      - `msgid: "dropping this commit would overwrite local changes; aborting"`
      - `msgstr: "премахването на това подаване ще презапише локалните промѐни, действието се преустановява"`
      - `suggest_msgstr: "премахването на това подаване би презаписало локалните промѐни; действието се преустановява"`

  13. The automatic setup is described as manual. Source: failed to get
      upstream, if you want to record base commit automatically, please use git
      branch --set-upstream-to to track a remote branch. Or you could specify
      base commit by --base=<base-commit-id> manually. Translation: следеният
      клон не може да се установи. Ако искате ръчно да го зададете, използвайте
      git branch --set-upstream-to. Може ръчно да зададете базово подаване чрез
      --base=…. "Ако искате ръчно да го зададете" means "If you want to set it
      manually". The source tells the user to set an upstream so the base
      commit is recorded automatically, and only the --base form is manual.
      Both steps are labeled "ръчно" ("manually"), and "to track a remote
      branch" is omitted.
      - `severity: P1`
      - `msgid: "failed to get upstream, if you want to record base commit automatically,\\nplease use git branch --set-upstream-to to track a remote branch.\\nOr you could specify base commit by --base=<base-commit-id> manually"`
      - `msgstr: "следеният клон не може да се установи.  Ако искате ръчно да го\\nзададете, използвайте:\\n\\n    git branch --set-upstream-to\\n\\nМоже ръчно да зададете базово подаване чрез „--base=<ИДЕНТИФИКАТОР_НА_БАЗОВО_ПОДАВАНЕ>“."`
      - `suggest_msgstr: "следеният клон не може да се установи.  Ако искате базовото подаване\\nда се записва автоматично, задайте следен отдалечен клон с:\\n\\n    git branch --set-upstream-to\\n\\nИли задайте базовото подаване ръчно чрез „--base=ИДЕНТИФИКАТОР_НА_БАЗОВО_ПОДАВАНЕ“."`

  14. The <glob> argument is labeled as a reference. Source ends with [(<rev> |
      <glob>)...]: a revision or a glob pattern such as "heads/*". Translation:
      [(РЕВИЗИЯ|УКАЗАТЕЛ)…]. "УКАЗАТЕЛ" means "reference" (the glossary word
      for "ref"), not a glob. "РЕВИЗИЯ" is also not the glossary word for
      "rev"/"revision", which is "версия".
      - `severity: P1`
      - `msgid: "git show-branch [-a | --all] [-r | --remotes] [--topo-order | --date-order]\\n                [--current] [--color[=<when>] | --no-color] [--sparse]\\n                [--more=<n> | --list | --independent | --merge-base]\\n                [--no-name | --sha1-name] [--topics]\\n                [(<rev> | <glob>)...]"`
      - `msgstr: "git show-branch [-a|--all] [-r|--remotes] [--topo-order|--date-order]\\n                [--current] [--color[=КОГА]|--no-color] [--sparse]\\n                [--more=БРОЙ|--list|--independent|--merge-base]\\n                [--no-name|--sha1-name] [--topics]\\n                [(РЕВИЗИЯ|УКАЗАТЕЛ)…]"`
      - `suggest_msgstr: "git show-branch [-a|--all] [-r|--remotes] [--topo-order|--date-order]\\n                [--current] [--color[=КОГА]|--no-color] [--sparse]\\n                [--more=БРОЙ|--list|--independent|--merge-base]\\n                [--no-name|--sha1-name] [--topics]\\n                [(ВЕРСИЯ|ШАБЛОН)…]"`

  15. "Pack version" is the version field in a pack header, not the packaging
      of some other version. Source: pack version %<PRIu32> unsupported. `git
      index-pack` dies when the pack format version is not supported.
      Translation: пакетирането на версия „%<PRIu32>“ не се поддържа. That
      means "packaging of version N is not supported".
      - `severity: P1`
      - `msgid: "pack version %<PRIu32> unsupported"`
      - `msgstr: "пакетирането на версия „%<PRIu32>“ не се поддържа"`
      - `suggest_msgstr: "версия „%<PRIu32>“ на пакетния формат не се поддържа"`

  16. "Would discard" is stated as something that will happen. Source:
      squashing %s (%s) would discard its message, please combine them using
      '--edit'. This is returned as an error, so the squash does not discard
      the message. Translation: вкарването на %s (%s) ще изостави съобщението
      му, обединете ги с „--edit". "ще изостави" means "will discard/abandon".
      Use a conditional such as "би изоставило".
      - `severity: P1`
      - `msgid: "squashing %s (%s) would discard its message, please combine them using '--edit'"`
      - `msgstr: "вкарването на %s (%s) ще изостави съобщението му, обединете ги с „--edit“"`
      - `suggest_msgstr: "вкарването на %s (%s) би изоставило съобщението му, обединете ги с „--edit“"`

  17. Same counterfactual as the discard message. Source: squashing %s (%s)
      would overwrite 'squash!' message, please combine them using '--edit'.
      The squash is refused, so the 'squash!' message is not overwritten.
      Translation: вкарването на %s (%s) ще презапише съобщението „squash!",
      обединете ги с „--edit". "ще презапише" means "will overwrite". Use "би
      презаписало".
      - `severity: P1`
      - `msgid: "squashing %s (%s) would overwrite 'squash!' message, please combine them using '--edit'"`
      - `msgstr: "вкарването на %s (%s) ще презапише съобщението „squash!“, обединете ги с „--edit“"`
      - `suggest_msgstr: "вкарването на %s (%s) би презаписало съобщението „squash!“, обединете ги с „--edit“"`

  18. Dry-run help says the branches will be deleted. Source: with
      --delete-merged, only print which branches would be deleted. This is the
      help for `--dry-run`: it only prints the branches that would be deleted.
      Translation: с „--delete-merged“ — само извеждане кои клони ще се
      изтрият. "ще се изтрият" means "will be deleted". The actual deletion
      message is separate; this option must stay conditional, for example "биха
      се изтрили" ("would be deleted").
      - `severity: P1`
      - `msgid: "with --delete-merged, only print which branches would be deleted"`
      - `msgstr: "с „--delete-merged“ — само извеждане кои клони ще се изтрият"`
      - `suggest_msgstr: "с „--delete-merged“ — само извеждане кои клони биха се изтрили"`

  19. "Valid" is translated as "permitted". Source: '%s' is not a valid branch
      or pattern. Git rejects an argument it could not parse as a branch name
      or a pattern (`git branch --forked-from`). Translation: „%s“ не е
      позволено име за клон или шаблон. "позволено" means "allowed/permitted",
      which reads as a policy rejection, and "име" ("name") is not in the
      source.
      - `severity: P2`
      - `msgid: "'%s' is not a valid branch or pattern"`
      - `msgstr: "„%s“ не е позволено име за клон или шаблон"`
      - `suggest_msgstr: "„%s“ не е валиден клон или шаблон"`

  20. "the system" became "the help system". Source ends with: See 'git help
      git' for an overview of the system. `git help git` summarizes Git.
      Translation: За преглед на системата за помощ използвайте: git help git.
      "системата за помощ" means "the help system". The first sentence also
      turns "some concept guides" into "наличните въведения" ("the available
      introductions"), dropping both "some" and "concept".
      - `severity: P2`
      - `msgid: "'git help -a' and 'git help -g' list available subcommands and some\\nconcept guides. See 'git help <command>' or 'git help <concept>'\\nto read about a specific subcommand or concept.\\nSee 'git help git' for an overview of the system."`
      - `msgstr: "„git help -a“ извежда наличните подкоманди, а „git help -g“ извежда наличните\\nвъведения.  За помощ за специфична КОМАНДА ползвайте:\\n\\n    git help КОМАНДА\\n\\nЗа някое определено ПОНЯТИЕ използвайте:\\n\\n    git help ПОНЯТИЕ\\n\\nЗа преглед на системата за помощ използвайте:\\n\\n    git help git"`
      - `suggest_msgstr: "„git help -a“ извежда наличните подкоманди, а „git help -g“ извежда някои\\nвъведения в понятия.  За помощ за специфична КОМАНДА ползвайте:\\n\\n    git help КОМАНДА\\n\\nЗа някое определено ПОНЯТИЕ използвайте:\\n\\n    git help ПОНЯТИЕ\\n\\nЗа преглед на системата използвайте:\\n\\n    git help git"`

  21. "Deprecated" is rendered as a prohibition. Source: --mixed with paths is
      deprecated; use 'git reset -- <paths>' instead. Translation: опцията
      „--mixed“ не бива да се използва заедно с пътища. "не бива да се
      използва" means "should not be used". The replacement command is present
      and correct. In this same batch, "have been deprecated" is translated
      "вече е остаряло" ("is now obsolete"); "остаряла" matches that term. The
      source deprecates this form of the option, it does not forbid it outright.
      - `severity: P2`
      - `msgid: "--mixed with paths is deprecated; use 'git reset -- <paths>' instead."`
      - `msgstr: "опцията „--mixed“ не бива да се използва заедно с пътища.  Вместо това изпълнете:\\n\\n    git reset -- ПЪТ…"`
      - `suggest_msgstr: "опцията „--mixed“ заедно с пътища е остаряла.  Вместо това изпълнете:\\n\\n    git reset -- ПЪТ…"`

  22. Option-group heading translated as "Additional". Source: Advanced. It is
      the hidden option group in `git fast-import`, next to "Common", "Marks",
      and "Signing". Translation: Допълнителни, which means "Additional", not
      "Advanced".
      - `severity: P2`
      - `msgid: "Advanced"`
      - `msgstr: "Допълнителни"`
      - `suggest_msgstr: "Разширени"`

  23. "You can run git stash pop" gained an extra "try". Source: You can run
      "git stash pop" or "git stash drop" at any time. Translation: Може да
      пробвате да ги приложите чрез git stash pop. "пробвате" means "try", so
      pop is presented as an attempt rather than a command the user can run.
      The rest (autostash exists, changes are safe, drop discards them) matches
      the source.
      - `severity: P2`
      - `msgid: "Autostash exists; creating a new stash entry.\\nYour changes are safe in the stash.\\nYou can run \\\"git stash pop\\\" or \\\"git stash drop\\\" at any time.\\n"`
      - `msgstr: "Съществува автоматично скатано.  Създава се нов запис за скатано.\\nПромѐните ви са надеждно скатани.  Може да пробвате да ги приложите чрез\\n\\n    git stash pop\\n\\nили да ги изхвърлите чрез:\\n\\n    git stash drop\\n\\nкогато поискате.\\n"`
      - `suggest_msgstr: "Съществува автоматично скатано.  Създава се нов запис за скатано.\\nПромѐните ви са надеждно скатани.  Може да ги приложите чрез\\n\\n    git stash pop\\n\\nили да ги изхвърлите чрез:\\n\\n    git stash drop\\n\\nкогато поискате.\\n"`

  24. The opening instruction and "commit" are weakened. Source starts with
      "Resolve all conflicts manually, mark them as resolved", then "skip this
      commit". Translation starts with "След коригирането на конфликтите
      отбележете решаването им" ("After correcting the conflicts, mark their
      resolution"), so resolving every conflict by hand is only a precondition
      and both "all" and "manually" are gone. "skip this commit" is "прескочите
      тази кръпка" ("skip this patch"). The glossary uses "подаване" for commit
      and "кръпка" for patch; this sentence is about the commit being replayed.
      - `severity: P2`
      - `msgid: "Resolve all conflicts manually, mark them as resolved with\\n\\\"git add/rm <conflicted_files>\\\", then run \\\"git rebase --continue\\\".\\nYou can instead skip this commit: run \\\"git rebase --skip\\\".\\nTo abort and get back to the state before \\\"git rebase\\\", run \\\"git rebase --abort\\\"."`
      - `msgstr: "След коригирането на конфликтите отбележете решаването им чрез:\\n\\n    git add/rm ФАЙЛ_С_КОНФЛИКТ…\\n\\nи изпълнете:\\n\\n    git rebase --continue\\n\\nАко предпочитате да прескочите тази кръпка, изпълнете:\\n\\n    git rebase --skip\\n\\nЗа да преустановите пребазирането и да се върнете към първоначалното състояние, изпълнете:\\n\\n    git rebase --abort"`
      - `suggest_msgstr: "Коригирайте всички конфликти ръчно, отбележете решаването им чрез:\\n\\n    git add/rm ФАЙЛ_С_КОНФЛИКТ…\\n\\nи изпълнете:\\n\\n    git rebase --continue\\n\\nАко предпочитате да прескочите това подаване, изпълнете:\\n\\n    git rebase --skip\\n\\nЗа да преустановите пребазирането и да се върнете към състоянието преди „git rebase“, изпълнете:\\n\\n    git rebase --abort"`

  25. "Would make it empty" is stated as a future result. Source: doing so
      would make it empty. Git is refusing the amend, so the empty commit is
      not created. Translation: Това действие ще превърне подаването в празно.
      "ще превърне" means "will turn". The --allow-empty option and `git reset
      HEAD^` are preserved. Use a conditional such as "би превърнало" ("would
      turn").
      - `severity: P2`
      - `msgid: "You asked to amend the most recent commit, but doing so would make\\nit empty. You can repeat your command with --allow-empty, or you can\\nremove the commit entirely with \\\"git reset HEAD^\\\".\\n"`
      - `msgstr: "Поискахте да поправите последното си подаване.  Това действие ще превърне\\nподаването в празно.  Може или да го повторите като разрешите такива подавания\\nс опцията „--allow-empty“, или да го изтриете от историята с командата:\\n\\n    git reset HEAD^\\n"`
      - `suggest_msgstr: "Поискахте да поправите последното си подаване.  Това действие би превърнало\\nподаването в празно.  Може или да го повторите като разрешите такива подавания\\nс опцията „--allow-empty“, или да го изтриете от историята с командата:\\n\\n    git reset HEAD^\\n"`

  26. "Unmerged paths" and the point of `git add` are softened. Source: You
      still have unmerged paths in your index. You should 'git add' each file
      with resolved conflicts to mark them as such. Translation: Индексът все
      още съдържа неслети промѐни. След корекция на конфликтите изпълнете git
      add върху поправените файлове. "неслети промѐни" means "unmerged
      changes", not unmerged paths, and "to mark them as such" (mark the
      resolved files in the index) is omitted. "You might run `git rm`" is an
      optional hint; "За да приемете … изпълнете git rm върху изтритите
      файлове" makes it the way to accept "deleted by them" and changes "a
      file" into "the deleted files".
      - `severity: P2`
      - `` msgid: "You still have unmerged paths in your index.\\nYou should 'git add' each file with resolved conflicts to mark them as such.\\nYou might run `git rm` on a file to accept \\\"deleted by them\\\" for it." ``
      - `msgstr: "Индексът все още съдържа неслети промѐни.\\nСлед корекция на конфликтите изпълнете\\n\\n    git add\\n\\nвърху поправените файлове.  За да приемете „изтрити от тях“, изпълнете:\\n\\n    git rm\\n\\nвърху изтритите файлове."`
      - `suggest_msgstr: "В индекса все още има неслети пътища.\\nМаркирайте всеки файл с коригиран конфликт като такъв с:\\n\\n    git add\\n\\nАко искате да приемете „изтрит от тях“ за някой файл, може да изпълните:\\n\\n    git rm\\n\\nвърху него."`

  27. "Tools other than Git" lost the "other than Git" restriction. Source: if
      you use tools other than Git to access this repository it may not be an
      option to migrate to reftables. Translation: ако ще ползвате други
      инструменти, за да достъпвате хранилището, meaning "if you are going to
      use other tools to access the repository". Git itself supports the
      reftable format; the warning is about non-Git tools. Two smaller
      mismatches: "the remote you are trying to fetch from" became "от което се
      опитвате да доставите обекти" ("from which you are trying to fetch
      objects"), and the two choices mix moods ("приемате" is present,
      "мигрирайте" is imperative).
      - `severity: P2`
      - `msgid: "You're on a case-insensitive filesystem, and the remote you are\\ntrying to fetch from has references that only differ in casing. It\\nis impossible to store such references with the 'files' backend. You\\ncan either accept this as-is, in which case you won't be able to\\nstore all remote references on disk. Or you can alternatively\\nmigrate your repository to use the 'reftable' backend with the\\nfollowing command:\\n\\n    git refs migrate --ref-storage-format=reftable\\n\\nPlease keep in mind that not all implementations of Git support this\\nnew format yet. So if you use tools other than Git to access this\\nrepository it may not be an option to migrate to reftables.\\n"`
      - `msgstr: "Ползвате файлова система, която не различава главни от малки букви,\\nа отдалеченото хранилище, от което се опитвате да доставите обекти,\\nсъдържа указатели, които се различават само по регистъра си.\\nНевъзможно е да запазите всички такива указатели със съхраняване\\nбазирано на файлове („files“).  Имате два избора:\\n\\n  ⁃ или приемате положението и факта, че не може да съхраните\\n    всички указатели;\\n  ⁃ или мигрирайте хранилището си да съхранява указатели чрез\\n    таблица („reftable“) с командата:\\n\\n    git refs migrate --ref-storage-format=reftable\\n\\nНе всички реализации на Git поддържат новия формат.  Затова, ако ще\\nползвате други инструменти, за да достъпвате хранилището, миграцията\\nкъм съхраняването на указателите чрез таблица може да не е подходящо\\nрешение за вас.\\n"`
      - `suggest_msgstr: "Ползвате файлова система, която не различава главни от малки букви,\\nа отдалеченото хранилище, от което се опитвате да доставите,\\nсъдържа указатели, които се различават само по регистъра си.\\nНевъзможно е да запазите такива указатели със съхраняване\\nбазирано на файлове („files“).  Имате два избора:\\n\\n  ⁃ или приемате положението и факта, че не може да съхраните\\n    всички указатели;\\n  ⁃ или мигрирате хранилището си да съхранява указатели чрез\\n    таблица („reftable“) с командата:\\n\\n    git refs migrate --ref-storage-format=reftable\\n\\nНе всички реализации на Git поддържат новия формат засега.  Затова, ако\\nползвате инструменти, различни от Git, за да достъпвате това\\nхранилище, миграцията към съхраняването на указателите чрез таблица може да не е подходящо\\nрешение за вас.\\n"`

  28. "Retrieve the branch" and "set the upstream" are both narrowed. Source:
      run "git fetch" to retrieve it (the upstream branch that already exists
      at the remote). Translation: да получите информацията за него, meaning
      "to get the information about it", and "that already exists" is omitted.
      Source: use "git push -u" to set the upstream config as you push.
      Translation: за да настроите към кой клон да се изтласква, meaning "to
      configure which branch to push to". Upstream configuration also drives
      pull and status; the glossary term is "следен клон", not only a push
      target.
      - `severity: P2`
      - `msgid: "\\nIf you are planning on basing your work on an upstream\\nbranch that already exists at the remote, you may need to\\nrun \\\"git fetch\\\" to retrieve it.\\n\\nIf you are planning to push out a new local branch that\\nwill track its remote counterpart, you may want to use\\n\\\"git push -u\\\" to set the upstream config as you push."`
      - `msgstr: "\\nАко искате да базирате работата си на клон от отдалечено хранилище, може \\nда се наложи да изпълните „git fetch“, за да получите информацията за него.\\n\\nАко искате да изтласкате нов, локален клон, който да следи отдалечен клон,\\nможе да използвате\\n\\n   git push -u\\n\\nза да настроите към кой клон да се изтласква."`
      - `suggest_msgstr: "\\nАко искате да базирате работата си на вече съществуващ следен\\nклон в отдалеченото хранилище, може да се наложи да изпълните „git fetch“, за да го доставите.\\n\\nАко искате да изтласкате нов локален клон, който да следи съответния\\nотдалечен клон, може да използвате\\n\\n    git push -u\\n\\nза да зададете следения клон още с изтласкването."`

  29. The placeholder <valid-branch> is explained as an existing branch.
      Source: checking out '%s' failed. Try 'git bisect start <valid-branch>'.
      Translation uses СЪЩЕСТВУВАЩ_КЛОН, meaning "EXISTING_BRANCH". Checkout
      can fail for a branch that exists; "valid" is the property the hint asks
      for. "Try" is also rendered as "Изпълнете" ("Run"), which drops the
      suggestion and makes it a direct instruction.
      - `severity: P2`
      - `msgid: "checking out '%s' failed. Try 'git bisect start <valid-branch>'."`
      - `msgstr: "Неуспешно преминаване към „%s“.  Изпълнете командата:\\n\\n    git bisect start СЪЩЕСТВУВАЩ_КЛОН"`
      - `suggest_msgstr: "Неуспешно преминаване към „%s“.  Пробвайте:\\n\\n    git bisect start ВАЛИДЕН_КЛОН"`

  30. "Safe" is translated as "duly". Source: could not apply autostash; your
      changes are safe in the stash. Translation: автоматично скатаното не може
      да се приложи, промените ви са надлежно запазени в него. The first clause
      is accurate. "надлежно запазени" means "duly/properly saved", not "safe"
      (not lost). The same source wording elsewhere in this commit uses
      "надеждно" ("reliably") for "safe".
      - `severity: P2`
      - `msgid: "could not apply autostash; your changes are safe in the stash"`
      - `msgstr: "автоматично скатаното не може да се приложи, промените ви са надлежно запазени в него"`
      - `suggest_msgstr: "автоматично скатаното не може да се приложи, промѐните ви са в безопасност в скатаното"`

  31. "Original HEAD" is hard to parse and does not name HEAD. `git bisect
      reset` failed to check out the branch or commit saved at the start of the
      bisect. Source: could not check out original HEAD '%s'. Translation:
      първоначално указаното „%s“ в указателя „HEAD“ не може да се изтегли.
      That means "the initially indicated '%s' in the HEAD ref cannot be
      checked out". "указаното в указателя" ("what was indicated in the
      pointer") does not clearly say that '%s' is the original HEAD.
      - `severity: P2`
      - `msgid: "could not check out original HEAD '%s'. Try 'git bisect reset <commit>'."`
      - `msgstr: "първоначално указаното „%s“ в указателя „HEAD“ не може да се\\nизтегли.  Пробвайте да изпълните командата\\n\\n    git bisect reset ПОДАВАНЕ"`
      - `suggest_msgstr: "Първоначалният „HEAD“ („%s“) не може да се изтегли.  Пробвайте:\\n\\n    git bisect reset ПОДАВАНЕ"`

  32. "Base MIDX" is translated as the main MIDX. Source: could not open bitmap
      for base MIDX. This warns when the bitmap of `midx->base_midx` (the
      underlying multi-pack index in an incremental chain) cannot be opened.
      Translation: битовата маска за основния индекс за множество пакети не
      може да се отвори. "основния" means "the main/primary one", which is
      ambiguous next to the incremental MIDX that triggered the warning.
      "базовия" matches "base".
      - `severity: P2`
      - `msgid: "could not open bitmap for base MIDX"`
      - `msgstr: "битовата маска за основния индекс за множество пакети не може да се отвори"`
      - `suggest_msgstr: "битовата маска за базовия индекс за множество пакети не може да се отвори"`

  33. Each branch has one upstream, but the translation uses a plural. Source:
      delete merged branches whose upstream matches <pattern> (repeatable).
      Translation: изтриване на слетите клони, чиито следени клони напасват
      ШАБЛОНа. "чиито следени клони напасват" means "whose tracked branches
      match" (plural). The placeholder is also "ШАБЛОНа": the final "а" is a
      lowercase letter stuck onto the uppercase placeholder to form a definite
      article.
      - `severity: P2`
      - `msgid: "delete merged branches whose upstream matches <pattern> (repeatable)"`
      - `msgstr: "изтриване на слетите клони, чиито следени клони напасват ШАБЛОНа (опцията може да се повтаря)"`
      - `suggest_msgstr: "изтриване на слетите клони, чийто следен клон напасва ШАБЛОН (опцията може да се повтаря)"`

  34. A Latin letter is mixed into the Bulgarian word for "not". Source: exit
      with a zero status even if nothing matched. This is `git rm
      --ignore-unmatch`. Translation: изходният код да е 0, дори ако никой файл
      не e напаснал с шаблона за изтриване. In "не e" the second letter is
      U+0065 LATIN SMALL LETTER E, not U+0435 CYRILLIC SMALL LETTER IE. The two
      look the same. The added "с шаблона за изтриване" ("the deletion
      pattern") is not in the source.
      - `severity: P2`
      - `msgid: "exit with a zero status even if nothing matched"`
      - `msgstr: "изходният код да е 0, дори ако никой файл не e напаснал с шаблона за изтриване"`
      - `suggest_msgstr: "изходният код да е 0, дори ако никой файл не е напаснал"`

  35. "Falling back" is translated as simply using that method. Source: falling
      back to non-local clone because of non-default object storage format. Git
      wanted a local clone and is switching to a non-local one. Translation:
      използва се нелокално клониране, защото форматът за съхранение на обекти
      е различен от стандартния. "използва се" means "is used", so the fallback
      (glossary: "резервен вариант") is lost. The reason itself is accurate.
      - `severity: P2`
      - `msgid: "falling back to non-local clone because of non-default object storage format"`
      - `msgstr: "използва се нелокално клониране, защото форматът за съхранение на обекти е различен от стандартния"`
      - `suggest_msgstr: "резервен вариант — нелокално клониране, защото форматът за съхранение на обекти е различен от стандартния"`

  36. The two different term placeholders are given the same label. Source:
      --term-(bad|new)=<term-new> and --term-(good|old)=<term-old>. Translation
      uses УПРАВЛЯВАЩА_ДУМА for both, so the bad/new term and the good/old term
      cannot be told apart. The glossary calls these "управляваща дума (за
      добро/лошо)". The other placeholders (КЪДЕ, ЛОШО, ДОБРО,
      ШАБЛОН_ЗА_ПЪТИЩА) match the source.
      - `severity: P2`
      - `msgid: "git bisect start [--term-(bad|new)=<term-new> --term-(good|old)=<term-old>]\\n                 [--no-checkout] [--first-parent] [--reset-when-found[=<where>]] [<bad> [<good>...]] [--] [<pathspec>...]"`
      - `msgstr: "git bisect start [--term-(bad|new)=УПРАВЛЯВАЩА_ДУМА --term-(good|old)=УПРАВЛЯВАЩА_ДУМА]\\n                 [--no-checkout] [--first-parent] [--reset-when-found[=КЪДЕ]]\\n                 [ЛОШО [ДОБРО…]] [--] [ШАБЛОН_ЗА_ПЪТИЩА…]"`
      - `suggest_msgstr: "git bisect start [--term-(bad|new)=УПРАВЛЯВАЩА_ДУМА_ЗА_ЛОШО --term-(good|old)=УПРАВЛЯВАЩА_ДУМА_ЗА_ДОБРО]\\n                 [--no-checkout] [--first-parent] [--reset-when-found[=КЪДЕ]]\\n                 [ЛОШО [ДОБРО…]] [--] [ШАБЛОН_ЗА_ПЪТИЩА…]"`

  37. "The next time Git touches it" is not "the next time Git works in that
      working copy". Source: in the working copy of '%s', LF will be replaced
      by CRLF the next time Git touches it. This is the warning that the next
      checkout or other update of that file will rewrite LF to CRLF in the
      worktree. Translation: следващия път, когато git работи в работното копие
      на „%s“, всеки знак „LF“ ще се заменѝ с последователността от знаци
      „CRLF". "когато git работи в работното копие" means "when git works in
      the working copy", and "всеки знак" ("every character") is not in the
      source. Unlike the "would be replaced" fatal error, "will" here is
      correct.
      - `severity: P2`
      - `msgid: "in the working copy of '%s', LF will be replaced by CRLF the next time Git touches it"`
      - `msgstr: "следващия път, когато git работи в работното копие на „%s“, всеки знак „LF“ ще се заменѝ с последователността от знаци „CRLF“"`
      - `suggest_msgstr: "в работното копие на „%s“ знакът „LF“ ще се замени с „CRLF“ следващия път, когато Git промени файла"`

  38. Singular placeholder translated as a plural. Source: note. It is the
      argument name of `--range-diff-notes=<note>`. Translation: БЕЛЕЖКИ, which
      means "NOTES". The source placeholder is singular.
      - `severity: P2`
      - `msgid: "note"`
      - `msgstr: "БЕЛЕЖКИ"`
      - `suggest_msgstr: "БЕЛЕЖКА"`

  39. Dry-run help uses a future "will be deleted". Source: only show which
      objects would be dropped. This is `git repack --dry-run` together with
      `--drop-filtered`: it lists objects that would be dropped and does not
      drop them. Translation: само извеждане кои обекти ще се изтрият. "ще се
      изтрият" means "will be deleted". "Dropped" is also not "deleted"; the
      sibling option text in English says "delete", but this sentence uses
      "would be dropped".
      - `severity: P2`
      - `msgid: "only show which objects would be dropped"`
      - `msgstr: "само извеждане кои обекти ще се изтрият"`
      - `suggest_msgstr: "само извеждане на обектите, които биха се изхвърлили"`

  40. "Override" is weakened to "change". Source: override notes behavior for
      the range diff. This is the help for `--range-diff-notes`, which replaces
      the usual notes behavior for the range diff. Translation: промяна на
      поведението на бележките за диапазонната разлика. "промяна" means "a
      change", not an override of the existing behavior.
      - `severity: P2`
      - `msgid: "override notes behavior for the range diff"`
      - `msgstr: "промяна на поведението на бележките за диапазонната разлика"`
      - `suggest_msgstr: "замяна на стандартното поведение на бележките за диапазонната разлика"`

  41. Each branch has one upstream, but the translation uses a plural. Source:
      print only branches whose upstream matches <branch> (repeatable).
      Translation: извеждане само на клоните, чиито следени клони напасват
      КЛОНа. "чиито следени клони напасват" means "whose tracked branches
      match" (plural). The placeholder "КЛОНа" also ends with a lowercase "а"
      used as a definite article.
      - `severity: P2`
      - `msgid: "print only branches whose upstream matches <branch> (repeatable)"`
      - `msgstr: "извеждане само на клоните, чиито следени клони напасват КЛОНа (опцията може да се повтаря)"`
      - `suggest_msgstr: "извеждане само на клоните, чийто следен клон напасва КЛОН (опцията може да се повтаря)"`

