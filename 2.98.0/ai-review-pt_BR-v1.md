🔍 Review Report

  - Review file: po/pt_BR.po
  - Review range: git-po-master..WORKTREE
  - Base commit: eb0087de1194 (git-po-master)
  - Head commit: 05f96f7f0cea
  - Commits: 9
    - 05f96f7f0cea l10n: pt_BR: update translation for Git 2.98
    - 4f0f0ebc8f64 l10n: pt_BR: update for new messages
    - 4c5140d7f2c5 l10n: pt_BR: translate remaining 'shallow' terms
    - 30e60c795749 l10n: pt_BR: polish wording and grammar
    - 2d91c11f7fed l10n: pt_BR: keep option metavariables in English
    - 35bed59f42d8 l10n: pt_BR: use glossary terms consistently
    - b7f4ef7ff9bd l10n: pt_BR: fix mistranslated messages
    - 537d99704168 l10n: pt_BR: fix column alignment in output
    - 3d0c3fe72a17 l10n: pt_BR: remove obsolete entries
  - Uncommitted changes: no

  - Review score: 97/100
  - Total entries: 405
  - Perfect (no issue): 372
  - With issues: 33

  - Critical (P0): 1
  - Major (P1): 5
  - Minor (P2): 27

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. Functional: add-patch.c matches the translated help with strncmp(p, "HUNKS
     SUMMARY", 13) and only then fills in the hunk counts. The translation
     starts that line with 'RESUMO DE PEDAÇOS - Pedaços: %d, USAR: %d, PULAR:
     %d', so the summary is skipped and the counts are never substituted. Keep
     the English prefix 'HUNKS SUMMARY'; the rest of the line can stay in
     Portuguese. 'hunk' as 'pedaço' matches the glossary.
     - `severity: P0`
     - `msgid: "j - go to the next undecided hunk, roll over at the bottom\\nJ - go to the next hunk, roll over at the bottom\\nk - go to the previous undecided hunk, roll over at the top\\nK - go to the previous hunk, roll over at the top\\ng - select a hunk to go to\\n/ - search for a hunk matching the given regex\\ns - split the current hunk into smaller hunks\\ne - manually edit the current hunk\\np - print the current hunk\\nP - print the current hunk using the pager\\n> - go to the next file, roll over at the bottom\\n< - go to the previous file, roll over at the top\\n? - print help\\nHUNKS SUMMARY - Hunks: %d, USE: %d, SKIP: %d\\n"`
     - `msgstr: "j - ir para o próximo pedaço indeciso, recomeçar do início ao atingir o final\\nJ - ir para o próximo pedaço, recomeçar do início ao atingir o final\\nk - ir para o pedaço indeciso anterior, recomeçar do fim ao atingir o início\\nK - ir para o pedaço anterior, recomeçar do fim ao atingir o início\\ng - selecionar um pedaço para ir\\n/ - procurar um pedaço que corresponda à regex fornecida\\ns - dividir o pedaço atual em pedaços menores\\ne - editar manualmente o pedaço atual\\np - exibir o pedaço atual\\nP - exibir o pedaço atual usando o paginador\\n> - ir para o próximo arquivo, recomeçar do início ao atingir o final\\n< - ir para o arquivo anterior, recomeçar do fim ao atingir o início\\n? - imprimir ajuda\\nRESUMO DE PEDAÇOS - Pedaços: %d, USAR: %d, PULAR: %d\\n"`
     - `suggest_msgstr: "j - ir para o próximo pedaço indeciso, recomeçar do início ao atingir o final\\nJ - ir para o próximo pedaço, recomeçar do início ao atingir o final\\nk - ir para o pedaço indeciso anterior, recomeçar do fim ao atingir o início\\nK - ir para o pedaço anterior, recomeçar do fim ao atingir o início\\ng - selecionar um pedaço para ir\\n/ - procurar um pedaço que corresponda à regex fornecida\\ns - dividir o pedaço atual em pedaços menores\\ne - editar manualmente o pedaço atual\\np - exibir o pedaço atual\\nP - exibir o pedaço atual usando o paginador\\n> - ir para o próximo arquivo, recomeçar do início ao atingir o final\\n< - ir para o arquivo anterior, recomeçar do fim ao atingir o início\\n? - imprimir ajuda\\nHUNKS SUMMARY - Pedaços: %d, USAR: %d, PULAR: %d\\n"`

  2. Terminology: the glossary keeps the Git object 'tree' in English and
     reserves 'árvore de trabalho' for 'working tree'. This sentence
     distinguishes those two concepts, but the translation renders both as
     'árvore' ('Compare uma árvore com a árvore de trabalho ou o índice').
     Elsewhere in this update, 'tree' is kept ('objetos tree', 'tree nomeada').
     - `severity: P1`
     - `msgid: "Compare a tree to the working tree or index"`
     - `msgstr: "Compare uma árvore com a árvore de trabalho ou o índice"`
     - `suggest_msgstr: "Compare uma tree com a árvore de trabalho ou o índice"`

  3. Accuracy: 'You must fully qualify the ref' tells the user to give the full
     ref name. 'Você deve qualificar totalmente a ref' uses 'qualificar' as if
     the ref must be made eligible, and it does not match this file's own
     wording for the same idiom, 'qualificando o nome por completo'. Also,
     'being pushed' is rendered as 'sendo enviado', while this translation
     otherwise uses 'fazer push' for push.
     - `severity: P1`
     - `msgid: "The destination you provided is not a full refname (i.e.,\\nstarting with \\\"refs/\\\"). We tried to guess what you meant by:\\n\\n- Looking for a ref that matches '%s' on the remote side.\\n- Checking if the <src> being pushed ('%s')\\n  is a ref in \\\"refs/{heads,tags}/\\\". If so we add a corresponding\\n  refs/{heads,tags}/ prefix on the remote side.\\n\\nNeither worked, so we gave up. You must fully qualify the ref."`
     - `msgstr: "O destino fornecido não é um nome de ref completo (ou seja,\\ncomeçando com \\\"refs/\\\"). Tentamos adivinhar o que você quis dizer:\\n\\n- Procurando por uma ref que corresponda a '%s' no lado remoto.\\n- Verificando se o <src> sendo enviado ('%s')\\n  é uma ref em \\\"refs/{heads,tags}/\\\". Se sim, adicionamos o prefixo\\n  refs/{heads,tags}/ correspondente no lado remoto.\\n\\nNenhum dos dois funcionou, então desistimos. Você deve qualificar totalmente a ref."`
     - `suggest_msgstr: "O destino fornecido não é um nome de ref completo (ou seja,\\ncomeçando com \\\"refs/\\\"). Tentamos adivinhar o que você quis dizer:\\n\\n- Procurando por uma ref que corresponda a '%s' no lado remoto.\\n- Verificando se o <src> de que se está fazendo push ('%s')\\n  é uma ref em \\\"refs/{heads,tags}/\\\". Se sim, adicionamos o prefixo\\n  refs/{heads,tags}/ correspondente no lado remoto.\\n\\nNenhum dos dois funcionou, então desistimos. Você deve qualificar o nome da ref por completo."`

  4. Accuracy: 'bundle version %d' is format version %d of a bundle, not the
     version of bundle number %d. 'gravar a versão do bundle %d' puts %d on
     'bundle' ('não é possível gravar a versão do bundle %d com algoritmo %s').
     The source refuses to write that bundle format version when the hash
     algorithm is incompatible.
     - `severity: P1`
     - `msgid: "cannot write bundle version %d with algorithm %s"`
     - `msgstr: "não é possível gravar a versão do bundle %d com algoritmo %s"`
     - `suggest_msgstr: "não é possível gravar um bundle na versão %d com o algoritmo %s"`

  5. Accuracy: the trailing 'ignoring' means Git will ignore that ref name. 'o
     remoto anunciou um nome de ref inválido '%s', ignorando' attaches
     'ignorando' to 'o remoto', as if the remote were ignoring something.
     - `severity: P1`
     - `msgid: "remote advertised invalid ref name '%s', ignoring"`
     - `msgstr: "o remoto anunciou um nome de ref inválido '%s', ignorando"`
     - `suggest_msgstr: "o remoto anunciou um nome de ref inválido '%s', que será ignorado"`

  6. Accuracy: same as the invalid ref name warning. 'o remoto anunciou um
     symref-target inválido '%s', ignorando' makes 'o remoto' the subject of
     'ignorando'. Git is the one ignoring the bad symref target.
     - `severity: P1`
     - `msgid: "remote advertised invalid symref-target '%s', ignoring"`
     - `msgstr: "o remoto anunciou um symref-target inválido '%s', ignorando"`
     - `suggest_msgstr: "o remoto anunciou um symref-target inválido '%s', que será ignorado"`

  7. Accuracy: 'fast Git data importers' means programs that import data into
     Git. 'dados do Git' reads as data that already belongs to Git ('Backend
     para importadores rápidos de dados do Git'). Use 'para o Git' so the
     direction matches the source.
     - `severity: P2`
     - `msgid: "Backend for fast Git data importers"`
     - `msgstr: "Backend para importadores rápidos de dados do Git"`
     - `suggest_msgstr: "Backend para importadores rápidos de dados para o Git"`

  8. Terminology and grammar: in Git, unpacked objects are loose objects, which
     this translation calls 'objetos soltos' (see 'unreachable loose objects').
     'descompactados' suggests decompression. 'Conte número' is also missing
     the article; 'Conte o número' is the natural phrasing.
     - `severity: P2`
     - `msgid: "Count unpacked number of objects and their disk consumption"`
     - `msgstr: "Conte número de objetos descompactados e seu consumo de disco"`
     - `suggest_msgstr: "Conte o número de objetos soltos e seu consumo de disco"`

  9. 'island' / 'islands' is left in English inside an otherwise Portuguese
     sentence ('%d island marcado, concluído.' / '%d islands marcados,
     concluído.'). It is not a command or option token (the option is
     --delta-island). Translate it and agree the participle in gender and
     number.
     - `severity: P2`
     - `msgid: "Marked %d island, done.\\n"`
     - `msgid_plural: "Marked %d islands, done.\\n"`
     - `msgstr: ["%d island marcado, concluído.\\n", "%d islands marcados, concluído.\\n"]`
     - `suggest_msgstr: ["%d ilha marcada, concluído.\\n", "%d ilhas marcadas, concluído.\\n"]`

  10. Fluency: 'by archive' means using an archive as the medium. 'Mova objetos
      e refs por archive' drops the article and the sense of means, so it reads
      as an incomplete calque. 'archive' can stay in English, consistent with
      the git-archive summary.
      - `severity: P2`
      - `msgid: "Move objects and refs by archive"`
      - `msgstr: "Mova objetos e refs por archive"`
      - `suggest_msgstr: "Mova objetos e refs por meio de um archive"`

  11. Accuracy: the source says 'shallow requests', not shallow clone. This
      error is raised from fetch-pack, so it also covers fetch. The added word
      'clone' narrows it ('O servidor não suporta solicitações de clone raso').
      The sibling string 'shallow clients' is translated 'clientes rasos'
      without adding 'clone'.
      - `severity: P2`
      - `msgid: "Server does not support shallow requests"`
      - `msgstr: "O servidor não suporta solicitações de clone raso"`
      - `suggest_msgstr: "O servidor não suporta solicitações rasas"`

  12. Grammar: 'revisão e autor' is a compound subject, but the verb stays
      singular in 'Mostre qual revisão e autor modificou pela última vez cada
      linha de um arquivo'. Use the plural 'modificaram', and repeat 'qual' so
      it applies to both nouns.
      - `severity: P2`
      - `msgid: "Show what revision and author last modified each line of a file"`
      - `msgstr: "Mostre qual revisão e autor modificou pela última vez cada linha de um arquivo"`
      - `suggest_msgstr: "Mostre qual revisão e qual autor modificaram por último cada linha de um arquivo"`

  13. Accuracy: 'Submodule changes to be committed' is a status heading for
      submodule changes, which may cover more than one submodule. 'Alterações
      no submódulo' means changes in one submodule. The sibling heading
      'Submodules changed but not updated:' is translated with the plural
      'Submódulos'.
      - `severity: P2`
      - `msgid: "Submodule changes to be committed:"`
      - `msgstr: "Alterações no submódulo a serem commitadas:"`
      - `suggest_msgstr: "Alterações de submódulo a serem commitadas:"`

  14. Accuracy: 'too many' is the reason for the warning, but 'Existem muitos
      objetos soltos inalcançáveis' only says there are many. 'objetos soltos'
      correctly follows the glossary for 'loose objects'.
      - `severity: P2`
      - `msgid: "There are too many unreachable loose objects; run 'git prune' to remove them."`
      - `msgstr: "Existem muitos objetos soltos inalcançáveis; execute 'git prune' para removê-los."`
      - `suggest_msgstr: "Existem objetos soltos inalcançáveis demais; execute 'git prune' para removê-los."`

  15. Accuracy: 'meld into previous commit' means fold the commit into the
      previous one. 'mesclar com o commit anterior' reads as a merge, and this
      help also documents the separate 'merge' command, which this translation
      keeps as 'merge'. The '-c' note says 'to reword the commit message', but
      'para alterar a mensagem do commit' only says 'change'; the 'reword' line
      above uses 'editar'.
      - `severity: P2`
      - `msgid: "\\nCommands:\\np, pick <commit> = use commit\\nr, reword <commit> = use commit, but edit the commit message\\ne, edit <commit> = use commit, but stop for amending\\ns, squash <commit> = use commit, but meld into previous commit\\nf, fixup [-C | -c] <commit> = like \\\"squash\\\" but keep only the previous\\n                   commit's log message, unless -C is used, in which case\\n                   keep only this commit's message; -c is same as -C but\\n                   opens the editor\\nx, exec <command> = run command (the rest of the line) using shell\\nb, break = stop here (continue rebase later with 'git rebase --continue')\\nd, drop <commit> = remove commit\\nl, label <label> = label current HEAD with a name\\nt, reset <label> = reset HEAD to a label\\nm, merge [-C <commit> | -c <commit>] <label> [# <oneline>]\\n        create a merge commit using the original merge commit's\\n        message (or the oneline, if no original merge commit was\\n        specified); use -c <commit> to reword the commit message\\nu, update-ref <ref> = track a placeholder for the <ref> to be updated\\n                      to this position in the new commits. The <ref> is\\n                      updated at the end of the rebase\\n\\nThese lines can be re-ordered; they are executed from top to bottom.\\n"`
      - `msgstr: "\\nComandos:\\np, pick <commit> = usar o commit\\nr, reword <commit> = usar o commit, mas editar a mensagem do commit\\ne, edit <commit> = usar o commit, mas parar para fazer amend\\ns, squash <commit> = usar o commit, mas mesclar com o commit anterior\\nf, fixup [-C | -c] <commit> = como \\\"squash\\\", mas manter apenas a mensagem de log\\n                   do commit anterior, a menos que -C seja usado, caso em que\\n                   mantém apenas a mensagem deste commit; -c é o mesmo que -C, mas\\n                   abre o editor\\nx, exec <command> = executar o comando (o resto da linha) usando o shell\\nb, break = parar aqui (continuar o rebase mais tarde com 'git rebase --continue')\\nd, drop <commit> = remover o commit\\nl, label <label> = rotular o HEAD atual com um nome\\nt, reset <label> = redefinir o HEAD para um rótulo\\nm, merge [-C <commit> | -c <commit>] <label> [# <oneline>]\\n        criar um merge commit usando a mensagem original do merge commit\\n        (ou o oneline, se nenhum merge commit original tiver sido\\n        especificado); use -c <commit> para alterar a mensagem do commit\\nu, update-ref <ref> = rastrear um placeholder para o <ref> a ser atualizado\\n                      para esta posição nos novos commits. O <ref> é\\n                      atualizado no final do rebase\\n\\nEstas linhas podem ser reordenadas; elas são executadas de cima para baixo.\\n"`
      - `suggest_msgstr: "\\nComandos:\\np, pick <commit> = usar o commit\\nr, reword <commit> = usar o commit, mas editar a mensagem do commit\\ne, edit <commit> = usar o commit, mas parar para fazer amend\\ns, squash <commit> = usar o commit, mas incorporá-lo ao commit anterior\\nf, fixup [-C | -c] <commit> = como \\\"squash\\\", mas manter apenas a mensagem de log\\n                   do commit anterior, a menos que -C seja usado, caso em que\\n                   mantém apenas a mensagem deste commit; -c é o mesmo que -C, mas\\n                   abre o editor\\nx, exec <command> = executar o comando (o resto da linha) usando o shell\\nb, break = parar aqui (continuar o rebase mais tarde com 'git rebase --continue')\\nd, drop <commit> = remover o commit\\nl, label <label> = rotular o HEAD atual com um nome\\nt, reset <label> = redefinir o HEAD para um rótulo\\nm, merge [-C <commit> | -c <commit>] <label> [# <oneline>]\\n        criar um merge commit usando a mensagem original do merge commit\\n        (ou o oneline, se nenhum merge commit original tiver sido\\n        especificado); use -c <commit> para editar a mensagem do commit\\nu, update-ref <ref> = rastrear um placeholder para o <ref> a ser atualizado\\n                      para esta posição nos novos commits. O <ref> é\\n                      atualizado no final do rebase\\n\\nEstas linhas podem ser reordenadas; elas são executadas de cima para baixo.\\n"`

  16. Grammar: 'tentativa de reinicializar repositório com formato de
      armazenamento de objetos diferente' omits the article. Other error
      messages in this translation use 'o repositório'.
      - `severity: P2`
      - `msgid: "attempt to reinitialize repository with different object storage format"`
      - `msgstr: "tentativa de reinicializar repositório com formato de armazenamento de objetos diferente"`
      - `suggest_msgstr: "tentativa de reinicializar o repositório com um formato de armazenamento de objetos diferente"`

  17. Grammar: 'tentativa de reinicializar repositório com payload de
      armazenamento de objetos diferente' omits the article before
      'repositório'.
      - `severity: P2`
      - `msgid: "attempt to reinitialize repository with different object storage payload"`
      - `msgstr: "tentativa de reinicializar repositório com payload de armazenamento de objetos diferente"`
      - `suggest_msgstr: "tentativa de reinicializar o repositório com um payload de armazenamento de objetos diferente"`

  18. Grammar: 'tentativa de reinicializar repositório com payload de
      armazenamento de referências diferente' omits the article before
      'repositório'.
      - `severity: P2`
      - `msgid: "attempt to reinitialize repository with different reference storage payload"`
      - `msgstr: "tentativa de reinicializar repositório com payload de armazenamento de referências diferente"`
      - `suggest_msgstr: "tentativa de reinicializar o repositório com um payload de armazenamento de referências diferente"`

  19. Fluency: 'its target is not being squashed' means that target commit is
      not part of the squash. 'não está passando por squash' is an unnatural
      calque of 'going through a squash'.
      - `severity: P2`
      - `msgid: "cannot squash %s (%s): its target is not being squashed"`
      - `msgstr: "não é possível fazer squash de %s (%s): o alvo dele não está passando por squash"`
      - `suggest_msgstr: "não é possível fazer squash de %s (%s): o alvo dele não está sendo incluído no squash"`

  20. Accuracy: the source says the dumb HTTP transport does not support
      shallow capabilities. 'não suporta clones rasos' drops 'capabilities' and
      narrows the statement to clones. 'shallow' is 'raso' in the glossary.
      - `severity: P2`
      - `msgid: "dumb http transport does not support shallow capabilities"`
      - `msgstr: "o transporte dumb http não suporta clones rasos"`
      - `suggest_msgstr: "o transporte dumb http não suporta capacidades rasas"`

  21. Terminology: 'base graph' is the base commit-graph, not a name to leave
      half-translated. 'IDs de base graph' mixes the two languages ('falha ao
      gravar o número correto de IDs de base graph').
      - `severity: P2`
      - `msgid: "failed to write correct number of base graph ids"`
      - `msgstr: "falha ao gravar o número correto de IDs de base graph"`
      - `suggest_msgstr: "falha ao gravar o número correto de IDs do grafo base"`

  22. Alignment: this usage text indents the alternate forms with three spaces
      ('   or:'). The translation shortens that to one space (' ou:'), so those
      lines no longer line up with the usual 'usage:' / 'or:' pair. 'ou:'
      itself matches the translated '   or: %s' entry. The prose sentence 'Run
      "git rev-parse --parseopt -h"...' is fine as 'Execute "git rev-parse
      --parseopt -h" para mais informações sobre o primeiro uso.'
      - `severity: P2`
      - `msgid: "git rev-parse --parseopt [<options>] -- [<args>...]\\n   or: git rev-parse --sq-quote [<arg>...]\\n   or: git rev-parse [<options>] [<arg>...]\\n\\nRun \\\"git rev-parse --parseopt -h\\\" for more information on the first usage."`
      - `msgstr: "git rev-parse --parseopt [<options>] -- [<args>...]\\n ou: git rev-parse --sq-quote [<arg>...]\\n ou: git rev-parse [<options>] [<arg>...]\\n\\nExecute \\\"git rev-parse --parseopt -h\\\" para mais informações sobre o primeiro uso."`
      - `suggest_msgstr: "git rev-parse --parseopt [<options>] -- [<args>...]\\n   ou: git rev-parse --sq-quote [<arg>...]\\n   ou: git rev-parse [<options>] [<arg>...]\\n\\nExecute \\\"git rev-parse --parseopt -h\\\" para mais informações sobre o primeiro uso."`

  23. Terminology: 'alternate refs' are refs read from a Git alternate (object
      alternates), not merely 'other refs'. 'refs alternativas' ('linha
      inválida ao analisar refs alternativas: %s') loses that meaning.
      - `severity: P2`
      - `msgid: "invalid line while parsing alternate refs: %s"`
      - `msgstr: "linha inválida ao analisar refs alternativas: %s"`
      - `suggest_msgstr: "linha inválida ao analisar refs de alternate: %s"`

  24. Grammar: 'missing --ref-storage-format=<format>' is an error that
      something is absent. 'faltando --ref-storage-format=<format>' is a
      participle calque. Sibling messages use 'ausente' ('valor ausente',
      'argumento ... ausente').
      - `severity: P2`
      - `msgid: "missing --ref-storage-format=<format>"`
      - `msgstr: "faltando --ref-storage-format=<format>"`
      - `suggest_msgstr: "falta --ref-storage-format=<format>"`

  25. Grammar: 'rejected %s' names the ref that was rejected. 'rejeitado %s
      porque raízes rasas não podem ser atualizadas' puts the participle before
      the ref name, so it does not read as '%s was rejected'. 'shallow roots'
      as 'raízes rasas' is fine ('shallow' is 'raso').
      - `severity: P2`
      - `msgid: "rejected %s because shallow roots are not allowed to be updated"`
      - `msgstr: "rejeitado %s porque raízes rasas não podem ser atualizadas"`
      - `suggest_msgstr: "%s foi rejeitado porque raízes rasas não podem ser atualizadas"`

  26. Accuracy: '--guess' second-guesses what 'git checkout <no-such-branch>'
      was meant to do. 'tentar adivinhar em 'git checkout <no-such-branch>'
      (padrão)' reads as guessing inside that command. '<no-such-branch>' is a
      placeholder and correctly left untranslated.
      - `severity: P2`
      - `msgid: "second guess 'git checkout <no-such-branch>' (default)"`
      - `msgstr: "tentar adivinhar em 'git checkout <no-such-branch>' (padrão)"`
      - `suggest_msgstr: "adivinhar a intenção de 'git checkout <no-such-branch>' (padrão)"`

  27. Accuracy: same '--guess' wording as the checkout option. 'tentar
      adivinhar em 'git switch <no-such-branch>'' does not say that Git guesses
      the intended branch.
      - `severity: P2`
      - `msgid: "second guess 'git switch <no-such-branch>'"`
      - `msgstr: "tentar adivinhar em 'git switch <no-such-branch>'"`
      - `suggest_msgstr: "adivinhar a intenção de 'git switch <no-such-branch>'"`

  28. Grammar: 'combine them' refers to the commit messages. 'combine-as' is
      feminine plural, but the sentence only has the singular 'a mensagem dele'
      ('fazer squash de %s (%s) descartaria a mensagem dele; combine-as usando
      '--edit''), so 'as' has no antecedent.
      - `severity: P2`
      - `msgid: "squashing %s (%s) would discard its message, please combine them using '--edit'"`
      - `msgstr: "fazer squash de %s (%s) descartaria a mensagem dele; combine-as usando '--edit'"`
      - `suggest_msgstr: "fazer squash de %s (%s) descartaria a mensagem dele; combine as mensagens usando '--edit'"`

  29. Grammar: 'combine them' refers to the messages. 'combine-as' has no
      feminine plural antecedent in 'fazer squash de %s (%s) sobrescreveria a
      mensagem 'squash!'; combine-as usando '--edit''.
      - `severity: P2`
      - `msgid: "squashing %s (%s) would overwrite 'squash!' message, please combine them using '--edit'"`
      - `msgstr: "fazer squash de %s (%s) sobrescreveria a mensagem 'squash!'; combine-as usando '--edit'"`
      - `suggest_msgstr: "fazer squash de %s (%s) sobrescreveria a mensagem 'squash!'; combine as mensagens usando '--edit'"`

  30. Terminology: 'lazy fetches' is left in English inside a Portuguese
      sentence ('lazy fetches aninhados demais (%d); um remoto promisor está
      apontando para o próprio repositório?'). 'promisor' can stay, as the
      remote type.
      - `severity: P2`
      - `msgid: "too many nested lazy fetches (%d); is a promisor remote pointing at the repository itself?"`
      - `msgstr: "lazy fetches aninhados demais (%d); um remoto promisor está apontando para o próprio repositório?"`
      - `suggest_msgstr: "fetches lazy aninhados demais (%d); um remoto promisor está apontando para o próprio repositório?"`

  31. Consistency: elsewhere in this translation 'dangling' is 'pendente'
      ('objetos pendentes', 'symref pendente', 'se tornará pendente'). This
      option help leaves the word in English: 'gravar objetos dangling em
      .git/lost-found'. The path .git/lost-found must stay as-is.
      - `severity: P2`
      - `msgid: "write dangling objects in .git/lost-found"`
      - `msgstr: "gravar objetos dangling em .git/lost-found"`
      - `suggest_msgstr: "gravar objetos pendentes em .git/lost-found"`

  32. Consistency: the git-archive summary keeps the noun 'archive' in English
      ('Crie um archive de arquivos'). Here both 'archive' and 'file' become
      'arquivo' ('gravar o arquivo compactado neste arquivo'), so the option
      reads as writing a file to a file.
      - `severity: P2`
      - `msgid: "write the archive to this file"`
      - `msgstr: "gravar o arquivo compactado neste arquivo"`
      - `suggest_msgstr: "gravar o archive neste arquivo"`

  33. Grammar: 'wrote %<PRIu32> objects while expecting %<PRIu32>' is a full
      clause. 'gravados %<PRIu32> objetos quando esperado %<PRIu32>' drops the
      verb, so the counts are not clearly what was written versus what was
      expected. Keep the %<PRIu32> placeholders unchanged.
      - `severity: P2`
      - `msgid: "wrote %<PRIu32> objects while expecting %<PRIu32>"`
      - `msgstr: "gravados %<PRIu32> objetos quando esperado %<PRIu32>"`
      - `suggest_msgstr: "foram gravados %<PRIu32> objetos quando se esperava %<PRIu32>"`

