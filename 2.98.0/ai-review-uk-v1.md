🔍 Review Report

  - Review file: po/uk.po
  - Review range: github/master..WORKTREE
  - Base commit: effcdde351a5 (github/master)
  - Head commit: 563ffb32f7af
  - Commits: 1
    - 563ffb32f7af l10n: uk: add 2.98 translation
  - Uncommitted changes: no

  - Review score: 95/100
  - Total entries: 299
  - Perfect (no issue): 270
  - With issues: 29

  - Critical (P0): 2
  - Major (P1): 14
  - Minor (P2): 13

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. The first "%s" is the remote name (for example "origin"), not a branch.
     Source: "You are pushing to remote '%s', which is not the upstream of your
     current branch '%s'". The translation calls that remote "віддаленої гілки"
     ("remote branch"), then the next lines correctly talk about which remote
     branch to update. "сховище" is this file's word for a remote; "посилання"
     is a ref; "гілка" is a branch.
     - `severity: P0`
     - `msgid: "You are pushing to remote '%s', which is not the upstream of\\nyour current branch '%s', without telling me what to push\\nto update which remote branch."`
     - `msgstr: "Ви надсилаєте до віддаленої гілки \\\"%s\\\", яка не є першоджерелом\\nвашої поточної гілки \\\"%s\\\", не кажучи мені, що надсилати\\nі яку віддалену гілку оновлювати."`
     - `suggest_msgstr: "Ви надсилаєте до віддаленого сховища \\\"%s\\\", яке не є першоджерелом\\nвашої поточної гілки \\\"%s\\\", не кажучи мені, що надсилати\\nі яку віддалену гілку оновлювати."`

  2. The only msgid "merges" is the "--follow" option argument in diff.c. The
     accepted value is the literal token "merges" (strcmp(arg, "merges")). Help
     would show "злиття", which Git will not accept. Other tokens in this
     update ("merge", "keep", "mixed", "soft", "hard") are left untranslated.
     - `severity: P0`
     - `msgid: "merges"`
     - `msgstr: "злиття"`
     - `suggest_msgstr: "merges"`

  3. "a wildcard refspec which had no matches" means the refspec itself
     contained a wildcard (for example refs/heads/*) and matched nothing. The
     translation "для визначника посилання, ви ввели символ підстановки" says
     the user entered a wildcard character for the refspec. "on the remote end"
     is the remote side, not "віддаленому призначенні" ("destination").
     - `severity: P1`
     - `msgid: "Generally this means that you provided a wildcard refspec which had no\\nmatches on the remote end."`
     - `msgstr: "Зазвичай це означає, що для визначника посилання, ви ввели символ підстановки, який не має збігів на віддаленому призначенні."`
     - `suggest_msgstr: "Зазвичай це означає, що ви вказали визначник посилання з символом підстановки, який не має\\nзбігів на віддаленому боці."`

  4. Source: "where \"$br\" is somehow empty and a 40-hex ref is created". That
     states two facts. The translation "де \"$br\" якимось чином порожнє,
     створює 40-hex посилання" makes $br the subject that creates the ref. Also
     missing the comma after "Наприклад" and after "Будь ласка".
     - `severity: P1`
     - `msgid: "Git normally never creates a ref that ends with 40 hex characters\\nbecause it will be ignored when you just specify 40-hex. These refs\\nmay be created by mistake. For example,\\n\\n  git switch -c $br $(git rev-parse ...)\\n\\nwhere \\\"$br\\\" is somehow empty and a 40-hex ref is created. Please\\nexamine these refs and maybe delete them. Turn this message off by\\nrunning \\\"git config set advice.objectNameWarning false\\\""`
     - `msgstr: "Зазвичай Git ніколи не створює посилання, яке закінчується 40-hex символами,\\nтому що воно буде проігноровано, якщо ви просто вкажете 40-hex. Такі посилання\\nможуть бути створені помилково. Наприклад\\n\\n  git switch -c $br $(git rev-parse ...)\\n\\nде \\\"$br\\\" якимось чином порожнє, створює 40-hex посилання. Будь ласка\\nперевірте ці посилання і, можливо, видаліть їх. Щоб вимкнути це повідомлення, виконайте\\n\\\"git config set advice.objectNameWarning false\\\""`
     - `suggest_msgstr: "Зазвичай Git ніколи не створює посилання, яке закінчується 40-hex символами,\\nтому що воно буде проігноровано, якщо ви просто вкажете 40-hex. Такі посилання\\nможуть бути створені помилково. Наприклад,\\n\\n  git switch -c $br $(git rev-parse ...)\\n\\nде \\\"$br\\\" якимось чином порожнє, і створюється посилання з 40-hex. Будь ласка,\\nперевірте ці посилання і, можливо, видаліть їх. Щоб вимкнути це повідомлення, виконайте\\n\\\"git config set advice.objectNameWarning false\\\""`

  5. "now names the non-existent remote '%s'": %s is a remote name (the old
     name after renaming a remote), not a ref. "віддалене посилання" is this
     file's term for a ref. remote.pushDefault stores a remote name. Use
     "віддалене сховище", as elsewhere for a remote.
     - `severity: P1`
     - `msgid: "The %s configuration remote.pushDefault in:\\n\\t%s:%d\\nnow names the non-existent remote '%s'"`
     - `msgstr: "Конфігурація %s remote.pushDefault у:\\n\\t%s:%d\\nтепер називає неіснуюче віддалене посилання \\\"%s\\\""`
     - `suggest_msgstr: "Конфігурація %s remote.pushDefault у:\\n\\t%s:%d\\nтепер називає неіснуюче віддалене сховище \\\"%s\\\""`

  6. "If you wish to commit it anyway" is followed by "git commit
     --allow-empty". "додати його" means "add it", which is a different Git
     operation.
     - `severity: P1`
     - `msgid: "The previous cherry-pick is now empty, possibly due to conflict resolution.\\nIf you wish to commit it anyway, use:\\n\\n    git commit --allow-empty\\n\\n"`
     - `msgstr: "Попереднє висмикування зараз порожнє, можливо, через вирішення конфлікту.\\nЯкщо ви все одно бажаєте додати його, скористайтесь командою\\n\\n    git commit --allow-empty\\n\\n"`
     - `suggest_msgstr: "Попереднє висмикування зараз порожнє, можливо, через вирішення конфлікту.\\nЯкщо ви все одно бажаєте закомітити його, скористайтесь:\\n\\n    git commit --allow-empty\\n\\n"`

  7. "cannot amend" means "git commit --amend" is refused during a rebase.
     "внести зміни" means "make changes" in general. The same wording is
     already used for the merge and cherry-pick variants; "cannot amend
     non-existing commit" in this file is "неможливо виправити".
     - `severity: P1`
     - `msgid: "You are in the middle of a rebase -- cannot amend."`
     - `msgstr: "Ви перебуваєте в процесі перебазування -- неможливо внести зміни."`
     - `suggest_msgstr: "Ви перебуваєте в процесі перебазування -- неможливо виправити коміт."`

  8. Source: "could not set upstream of HEAD to %s when it does not point to
     any branch." "it" is HEAD (there is no current branch). The translation "у
     %s, який не вказує на жодну гілку" attaches the clause to %s, the upstream
     being set, instead of to HEAD.
     - `severity: P1`
     - `msgid: "could not set upstream of HEAD to %s when it does not point to any branch"`
     - `msgstr: "не вдалося встановити першоджерельне сховище HEAD у %s, який не вказує на жодну гілку"`
     - `suggest_msgstr: "не вдалося встановити першоджерельне сховище HEAD у %s, оскільки HEAD не вказує на жодну гілку"`

  9. In "git cherry [-v] [<upstream> [<head> [<limit>]]]", "<head>" is a
     revision (default HEAD), not the body part. "голова" means head or leader.
     This file translates "<tip>" as "верхівка". Keep the argument name
     "<head>".
     - `severity: P1`
     - `msgid: "git cherry [-v] [<upstream> [<head> [<limit>]]]"`
     - `msgstr: "git cherry [-v] [<першоджерельне-сховище> [<голова> [<ліміт>]]]"`
     - `suggest_msgstr: "git cherry [-v] [<першоджерельне-сховище> [<head> [<ліміт>]]]"`

  10. This is the stash option help "include ignore files" (also include
      ignored files). "в тому числі" means "including" / "among other things"
      and does not work as a standalone option description.
      - `severity: P1`
      - `msgid: "include ignore files"`
      - `msgstr: "в тому числі файли ігнорування"`
      - `suggest_msgstr: "включати файли ігнорування"`

  11. "roll over at the bottom/top" means wrap around: at the end, continue
      from the start, and at the start, continue from the end (add-patch.c uses
      inc_mod/dec_mod for j/J/k/K and wraps ">" and "<" across files).
      "прокрутити" means "scroll".
      - `severity: P1`
      - `msgid: "j - go to the next undecided hunk, roll over at the bottom\\nJ - go to the next hunk, roll over at the bottom\\nk - go to the previous undecided hunk, roll over at the top\\nK - go to the previous hunk, roll over at the top\\ng - select a hunk to go to\\n/ - search for a hunk matching the given regex\\ns - split the current hunk into smaller hunks\\ne - manually edit the current hunk\\np - print the current hunk\\nP - print the current hunk using the pager\\n> - go to the next file, roll over at the bottom\\n< - go to the previous file, roll over at the top\\n? - print help\\nHUNKS SUMMARY - Hunks: %d, USE: %d, SKIP: %d\\n"`
      - `msgstr: "j — перейти до наступного невизначеного шматка, прокрутити у кінці\\nJ — перейти до наступного шматка, прокрутити у кінці\\nk — перейти до попереднього невизначеного шматка, прокрутити на початку\\nK — перейти до попереднього шматка, прокрутити на початку\\ng — вибрати шматок, до якого потрібно перейти\\n/ — шукати шматок, що відповідає заданому регулярному виразу\\ns — розділити поточний шматок на менші шматки\\ne — вручну редагувати поточний шматок\\np — вивести поточний шматок\\nP — вивести поточний шматок за допомогою пейджера\\n> — перейти до наступного файлу, прокрутити у кінці\\n< — перейти до попереднього файлу, прокрутити на початку\\n? — вивести довідку\\nПІДСУМОК ШМАТКІВ — Шматки: %d, ВИКОРИСТАНО: %d, ПРОПУЩЕНО: %d\\n"`
      - `suggest_msgstr: "j — перейти до наступного невизначеного шматка, у кінці перейти на початок\\nJ — перейти до наступного шматка, у кінці перейти на початок\\nk — перейти до попереднього невизначеного шматка, на початку перейти в кінець\\nK — перейти до попереднього шматка, на початку перейти в кінець\\ng — вибрати шматок, до якого потрібно перейти\\n/ — шукати шматок, що відповідає заданому регулярному виразу\\ns — розділити поточний шматок на менші шматки\\ne — вручну редагувати поточний шматок\\np — вивести поточний шматок\\nP — вивести поточний шматок за допомогою пейджера\\n> — перейти до наступного файлу, у кінці перейти на початок\\n< — перейти до попереднього файлу, на початку перейти в кінець\\n? — вивести довідку\\nПІДСУМОК ШМАТКІВ — Шматки: %d, ВИКОРИСТАНО: %d, ПРОПУЩЕНО: %d\\n"`

  12. "implies --full-name" means this option turns --full-name on. "мається на
      увазі" means "what is meant is".
      - `severity: P1`
      - `msgid: "list entire tree; not just current directory (implies --full-name)"`
      - `msgstr: "показувати все дерево, а не лише поточну директорію (мається на увазі --full-name)"`
      - `suggest_msgstr: "показувати все дерево, а не лише поточну директорію (передбачає --full-name)"`

  13. "defaulting to %d" means Git falls back to the default value %d. "зміна
      до значення за замовчуванням" reads as "a change to the default value"
      and does not say that this value is being used.
      - `severity: P1`
      - `msgid: "negative value for http.postBuffer; defaulting to %d"`
      - `msgstr: "відʼємне значення для http.postBuffer; зміна до значення за замовчуванням %d"`
      - `suggest_msgstr: "відʼємне значення для http.postBuffer; використовується значення за замовчуванням %d"`

  14. "reachable" is graph reachability. This file uses "досяжний" /
      "недосяжний" ("blob \"%s\" недосяжний з HEAD", "Розширення досяжних
      комітів"). "доступні" means "available". Source: "rebase all reachable
      commits up to the root(s)".
      - `severity: P1`
      - `msgid: "rebase all reachable commits up to the root(s)"`
      - `msgstr: "перебазувати всі доступні коміти до кореня(ів)"`
      - `suggest_msgstr: "перебазувати всі досяжні коміти до кореня(ів)"`

  15. "short read" means a read returned fewer bytes than requested. "помилка
      считування замалого вмісту" means "error reading too-small content", and
      "считування" is misspelled (this file uses "зчитування"). Source: "short
      read while indexing %s".
      - `severity: P1`
      - `msgid: "short read while indexing %s"`
      - `msgstr: "помилка считування замалого вмісту при індексації %s"`
      - `suggest_msgstr: "неповне зчитування при індексації %s"`

  16. "use 'merge-base --fork-point' to refine upstream" narrows the upstream
      boundary (the fork point). "зазначити першоджерельне сховище" means "to
      specify the upstream repository", which is a different action.
      - `severity: P1`
      - `msgid: "use 'merge-base --fork-point' to refine upstream"`
      - `msgstr: "скористайтесь \\\"merge-base --fork-point\\\", щоб зазначити першоджерельне сховище"`
      - `suggest_msgstr: "скористайтесь \\\"merge-base --fork-point\\\", щоб уточнити першоджерело"`

  17. "By default" is translated as "Зазвичай" ("usually"). This file uses "за
      замовчуванням" for "by default". The next sentence says the behavior is
      controlled by sendemail.confirm, so this is the configured default, not
      merely the usual case.
      - `severity: P2`
      - `msgid: "    The Cc list above has been expanded by additional\\n    addresses found in the patch commit message. By default\\n    send-email prompts before sending whenever this occurs.\\n    This behavior is controlled by the sendemail.confirm\\n    configuration setting.\\n\\n    For additional information, run 'git send-email --help'.\\n    To retain the current behavior, but squelch this message,\\n    run 'git config --global sendemail.confirm auto'.\\n\\n"`
      - `msgstr: "    Наведений вище список копій було розширено додатковими\\n    адресами, знайденими у дописі до коміту латки. Зазвичай\\n    send-email запитує перед надсиланням, коли це трапляється.\\n    Цю поведінку можна контролювати за допомогою параметра sendemail.confirm\\n    налаштування конфігурації.\\n\\n    Для отримання додаткової інформації виконайте команду \\\"git send-email --help\\\".\\n    Для утримання поточної поведінки, але без цього повідомлення,\\n    виконайте \\\"git config --global sendemail.confirm auto\\\".\\n\\n"`
      - `suggest_msgstr: "    Наведений вище список копій було розширено додатковими\\n    адресами, знайденими у дописі до коміту латки. За замовчуванням\\n    send-email запитує перед надсиланням, коли це трапляється.\\n    Цю поведінку можна контролювати за допомогою параметра sendemail.confirm\\n    налаштування конфігурації.\\n\\n    Для отримання додаткової інформації виконайте команду \\\"git send-email --help\\\".\\n    Для утримання поточної поведінки, але без цього повідомлення,\\n    виконайте \\\"git config --global sendemail.confirm auto\\\".\\n\\n"`

  18. "Checking connectivity" here is the object-graph check (fsck/fetch
      progress), not a network connection. Elsewhere this file uses
      "звʼязність" for that term ("перевірка звʼязності завершилася невдало",
      "перевірити лише звʼязність"). "підключення" means a connection. The
      uncounted string "Checking connectivity" already says "Перевірка
      підключення"; consider updating both together.
      - `severity: P2`
      - `msgid: "Checking connectivity (%d object)"`
      - `msgid_plural: "Checking connectivity (%d objects)"`
      - `msgstr: ["Перевірка підключення (%d обʼєкт)", "Перевірка підключення (%d обʼєкти)", "Перевірка підключення (%d обʼєктів)"]`
      - `suggest_msgstr: ["Перевірка звʼязності (%d обʼєкт)", "Перевірка звʼязності (%d обʼєкти)", "Перевірка звʼязності (%d обʼєктів)"]`

  19. "merges an updated upstream into a topic branch" names the direction: the
      updated upstream is merged into the topic branch. "об’єднує
      першоджерельні оновлення з тематичною гілкою" means "combines upstream
      updates with a topic branch" and drops "into".
      - `severity: P2`
      - `msgid: "Please enter a commit message to explain why this merge is necessary,\\nespecially if it merges an updated upstream into a topic branch.\\n\\n"`
      - `msgstr: "Будь ласка, введіть допис до коміту, щоб пояснити, чому це злиття є необхідним,\\nособливо якщо воно об’єднує першоджерельні оновлення з тематичною гілкою.\\n\\n"`
      - `suggest_msgstr: "Будь ласка, введіть допис до коміту, щоб пояснити, чому це злиття є необхідним,\\nособливо якщо воно зливає оновлене першоджерело в тематичну гілку.\\n\\n"`

  20. Source: "Using '%s' as the name for the initial branch." After the noun
      "Використання", "як" takes the genitive "назви", not the accusative
      "назву".
      - `severity: P2`
      - `msgid: "Using '%s' as the name for the initial branch. This default branch name\\nwill change to \\\"main\\\" in Git 3.0. To configure the initial branch name\\nto use in all of your new repositories, which will suppress this warning,\\ncall:\\n\\n\\tgit config --global init.defaultBranch <name>\\n\\nNames commonly chosen instead of 'master' are 'main', 'trunk' and\\n'development'. The just-created branch can be renamed via this command:\\n\\n\\tgit branch -m <name>\\n"`
      - `msgstr: "Використання \\\"%s\\\" як назву для початкової гілки. Ця назва гілки за замовчуванням\\nзміниться на \\\"main\\\" у Git 3.0. Щоб налаштувати початкову назву гілки,\\nяка буде використовуватися у всіх ваших нових сховищах, що приховає це попередження,\\nвиконайте:\\n\\n\\tgit config --global init.defaultBranch <назва>\\n\\nЗамість \\\"master\\\" зазвичай вибирають імена \\\"main\\\", \\\"trunk\\\" і\\n\\\"development\\\". Щойно створену гілку можна перейменувати за допомогою цієї команди:\\n\\n\\tgit branch -m <назва>\\n"`
      - `suggest_msgstr: "Використання \\\"%s\\\" як назви для початкової гілки. Ця назва гілки за замовчуванням\\nзміниться на \\\"main\\\" у Git 3.0. Щоб налаштувати початкову назву гілки,\\nяка буде використовуватися у всіх ваших нових сховищах, що приховає це попередження,\\nвиконайте:\\n\\n\\tgit config --global init.defaultBranch <назва>\\n\\nЗамість \\\"master\\\" зазвичай вибирають імена \\\"main\\\", \\\"trunk\\\" і\\n\\\"development\\\". Щойно створену гілку можна перейменувати за допомогою цієї команди:\\n\\n\\tgit branch -m <назва>\\n"`

  21. "payload" is left in English. For an object-storage URI (scheme://rest),
      the payload is the part after "://", not the format name. The sentence is
      not Ukrainian.
      - `severity: P2`
      - `msgid: "attempt to reinitialize repository with different object storage payload"`
      - `msgstr: "спроба переініціалізувати сховище з іншим payload зберігання обʼєктів"`
      - `suggest_msgstr: "спроба переініціалізувати сховище з іншим вмістом URI зберігання обʼєктів"`

  22. "payload" is left in English. For a reference-storage URI
      (scheme://rest), the payload is the part after "://", not the format
      name. The sentence is not Ukrainian.
      - `severity: P2`
      - `msgid: "attempt to reinitialize repository with different reference storage payload"`
      - `msgstr: "спроба переініціалізувати сховище з іншим payload зберігання посилань"`
      - `suggest_msgstr: "спроба переініціалізувати сховище з іншим вмістом URI зберігання посилань"`

  23. Source: "no directory given for '%s' option". Word order "для \"%s\"
      опції" should be "для опції \"%s\"."
      - `severity: P2`
      - `msgid: "no directory given for '%s' option\\n"`
      - `msgstr: "не вказано директорію для \\\"%s\\\" опції\\n"`
      - `suggest_msgstr: "не вказано директорію для опції \\\"%s\\\"\\n"`

  24. "aka" means the two spellings are the same path ("also known as"). "або"
      means "or", as if the user should choose between different paths. Source:
      "Did you mean ':%d:%s' aka ':%d:./%s'?".
      - `severity: P2`
      - `msgid: "path '%s' is in the index, but not '%s'\\nhint: Did you mean ':%d:%s' aka ':%d:./%s'?"`
      - `msgstr: "шлях \\\"%s\\\" є в індексі, але не \\\"%s\\\"\\nпідказка: ви мали на увазі \\\":%d:%s\\\" або \\\":%d:./%s\\\"?"`
      - `suggest_msgstr: "шлях \\\"%s\\\" є в індексі, але не \\\"%s\\\"\\nпідказка: ви мали на увазі \\\":%d:%s\\\", тобто \\\":%d:./%s\\\"?"`

  25. This file calls cone mode "режим конуса" ("ініціалізувати розріджений
      перехід в режимі конуса"). "неконусному режимі" is a coined adjective
      that does not match that term. Source: "please run from the toplevel
      directory in non-cone mode".
      - `severity: P2`
      - `msgid: "please run from the toplevel directory in non-cone mode"`
      - `msgstr: "будь ласка, запускайте з директорії верхнього рівня в неконусному режимі"`
      - `suggest_msgstr: "будь ласка, запускайте з директорії верхнього рівня в режимі без конуса"`

  26. "считування" is a misspelling. The rest of this file uses "зчитування"
      ("помилка зчитування", "під час зчитування"). Source: "read error while
      indexing %s".
      - `severity: P2`
      - `msgid: "read error while indexing %s"`
      - `msgstr: "помилка считування при індексації %s"`
      - `suggest_msgstr: "помилка зчитування при індексації %s"`

  27. "checked out at '%s'" means the branch is checked out in the worktree at
      that path. "що знаходиться в" means "which is located in". This file uses
      "переключено" for "checked out". Source: "refusing to fetch into branch
      '%s' checked out at '%s'".
      - `severity: P2`
      - `msgid: "refusing to fetch into branch '%s' checked out at '%s'"`
      - `msgstr: "відмовлено в отриманні в гілку \\\"%s\\\", що знаходиться в \\\"%s\\\""`
      - `suggest_msgstr: "відмовлено в отриманні в гілку \\\"%s\\\", переключену в \\\"%s\\\""`

  28. Source: "ssh-keygen -Y sign is needed for ssh signing (available in
      openssh version 8.2p1+)". "для ssh підписання" has the wrong word order
      ("для підписання SSH"). "(доступно" is neuter and does not agree with
      "потрібен" / ssh-keygen; "доступний" does.
      - `severity: P2`
      - `msgid: "ssh-keygen -Y sign is needed for ssh signing (available in openssh version 8.2p1+)"`
      - `msgstr: "ssh-keygen -Y sign потрібен для ssh підписання (доступно у openssh версії 8.2p1+)"`
      - `suggest_msgstr: "ssh-keygen -Y sign потрібен для підписання SSH (доступний у версії OpenSSH 8.2p1+)"`

  29. "assuming 'true'" is impersonal. "припускаю" is first person ("I
      assume"). Source: "unhandled branch.%s.rebase=%s; assuming 'true'".
      - `severity: P2`
      - `msgid: "unhandled branch.%s.rebase=%s; assuming 'true'"`
      - `msgstr: "необроблене значення branch.%s.rebase=%s; припускаю \\\"true\\\""`
      - `suggest_msgstr: "необроблене значення branch.%s.rebase=%s; припускається \\\"true\\\""`

