🔍 Review Report

  - Review score: 99/100
  - Total entries: 6476
  - Perfect (no issue): 6277
  - With issues: 199

  - Critical (score 0): 1
  - Major (score 1): 11
  - Minor (score 2): 187

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (score < 3)

    1. "ref"
       - score: 0
       - description: Critical terminology error: the glossary explicitly keeps
         the Git technical term 'ref' in English ('ref / refspec | ref /
         refspec'), but the standalone entry 'ref' is translated as 'referência'.
         This directly contradicts the glossary and will confuse users expecting
         the standard Git term.
       - suggest-msgstr: "ref"

    2. "borrow the objects from reference repositories"
       - score: 1
       - description: Semantic direction reversed: Portuguese 'emprestar' means
         'to lend' (to give out), while the English 'borrow' means 'to
         take/receive'. The message describes the local repository taking objects
         from the reference repositories when running a partial clone, so the
         translation conveys the opposite action (lending objects away). This is
         the only occurrence of 'emprestar' in the whole file. Suggest 'tomar
         emprestado' (to borrow).
       - suggest-msgstr: "tomar emprestado os objetos de repositórios de
         referência"

    3. "not something we can merge"
       - score: 1
       - description: Inconsistent article within the merge verb family. The
         glossary and most messages use 'fazer merge' without the definite
         article, while this entry uses 'fazer o merge'. Brazilian users see
         mixed 'fazer merge' / 'fazer o merge' in merge error messages.
       - suggest-msgstr: "não é algo que possamos fazer merge"

    4. "number of submodules fetched in parallel"
       - score: 1
       - description: The glossary prescribes 'fetch (fazer fetch)' as the
         technical verb, but this entry translates the past participle 'fetched'
         as 'buscados'. This diverges from the fetch family and creates
         terminology inconsistency.
       - suggest-msgstr: "número de submódulos com fetch feito em paralelo"

    5. "only one reference expected"
       - score: 1
       - description: The glossary keeps 'ref' untranslated, and related messages
         use 'ref' (e.g., 'only decorate refs', 'not tracking: ambiguous
         information for ref'). Translating 'reference' as 'referência' here
         breaks consistency for ref-related messages.
       - suggest-msgstr: "apenas uma ref esperada"

    6. "only one reference expected, %d given."
       - score: 1
       - description: Same 'reference' -> 'referência' inconsistency as the
         singular sibling; should use 'ref' per the glossary and the ref family.
       - suggest-msgstr: "apenas uma ref esperada, %d fornecida."

    7. "opendir('%s') failed"
       - score: 1
       - description: Syscall failure style is inconsistent with the dominant
         'executar <syscall> em ...' family in the file (e.g., 'não é possível
         executar opendir em '%s''). Prefer the 'executar' form for opendir to
         avoid mixing '<syscall>() falhou' and 'executar <syscall>' patterns.
       - suggest-msgstr: "não foi possível executar opendir em '%s'"

    8. "pathspec"
       - score: 1
       - description: Terminology inconsistency: the Git technical term
         'pathspec' is kept in English in all other messages (e.g., 'pathspec
         magic not supported', '--follow requires exactly one pathspec'), but
         this standalone entry translates it as 'especificação de caminho'. Users
         will see both 'pathspec' and its Portuguese paraphrase in the same
         interface.
       - suggest-msgstr: "pathspec"

    9. "push missing but relevant tags"
       - score: 1
       - description: The glossary prescribes 'push (fazer push)' as the
         technical verb. Most push-related option descriptions use 'fazer push de
         ...' (e.g., 'fazer push de tags'), but this entry uses the generic
         'enviar', creating inconsistency in the push family.
       - suggest-msgstr: "fazer push de tags ausentes, mas relevantes"

    10. "reference is not a tree: %s"
        - score: 1
        - description: Terminology inconsistency: the glossary keeps 'tree' in
          English, and sibling messages use 'tree' (e.g., 'não é uma tree: %s').
          This entry translates 'tree' as 'árvore', breaking the tree family
          consistency and adding an unnecessary Portuguese term.
        - suggest-msgstr: "a referência não é uma tree: %s"

    11. "show aliases in --all"
        - score: 1
        - description: Verb inconsistency in the large 'show ...' option family.
          The English verb 'show' is translated as both 'mostrar' and 'exibir'
          throughout this batch (e.g., 'mostrar informações do branch' vs 'exibir
          aliases em --all', 'exibir diff colorido', 'exibir progresso'). For a
          uniform CLI, one Portuguese verb should be chosen for all 'show' option
          descriptions.
        - suggest-msgstr: "mostrar aliases em --all"

    12. "submodule"
        - score: 1
        - description: Terminology error: the glossary explicitly maps
          'submodule' to 'submódulo', yet this standalone entry keeps the English
          word.
        - suggest-msgstr: "submódulo"

    13. "   or: %s"
        - score: 2
        - description: Alignment issue: the TRANSLATORS comment requires the
          colon to align with the one in the "usage: %s" translation, which is
          "uso: %s" (colon at column 4). The current translation "   ou: %s"
          keeps the colon at column 6, matching the English layout but not the
          translated "uso:" line, so the two colons no longer line up in
          monospace terminals.
        - suggest-msgstr: " ou: %s"

    14. "  (use \\\"git commit --amend\\\" to amend the current commit)"
        - score: 2
        - description: Terminology inconsistency: the file's own glossary maps
          "amend" to "amend (fazer amend)", and every other occurrence of the
          verb "amend" in this file is translated as "fazer amend" (e.g. "cannot
          amend" -> "não é possível fazer amend"). This entry uses "alterar"
          instead, breaking the established terminology. Meaning is otherwise
          correct.
        - suggest-msgstr: "  (use \\\"git commit --amend\\\" para fazer amend no
          commit atual)"

    15. "  Push  URL: %s"
        - score: 2
        - description: Alignment issue: the TRANSLATORS comment requires the
          colon to align with the one in the "  Fetch URL: %s" translation ("
          URL de Fetch: %s", colon at column 15). "  URL de Push: %s" puts the
          colon at column 14, one column off, so the two colons no longer align
          as they do in English ("Fetch URL:" / "Push  URL:").
        - suggest-msgstr: "  URL de Push : %s"

    16. "%s: Could not drop stash entry"
        - score: 2
        - description: Capitalization inconsistency: the translation capitalizes
          "Não" after the colon, while the sibling entry "%s: Unable to write new
          index file" is translated as "%s: não foi possível escrever o novo
          arquivo de índice" with lowercase "não". Portuguese convention (and the
          rest of this file) uses lowercase after a colon; the two messages
          should match.
        - suggest-msgstr: "%s: não foi possível descartar a entrada de stash"

    17. "%sAuthor:    %.*s <%.*s>"
        - score: 2
        - description: Alignment issue: in builtin/commit.c these three status
          lines ("Author:    ", "Date:      ", "Committer: ") are padded so all
          values start at column 11. "Autor:" is one character shorter than
          "Author:", so with the same four trailing spaces the value column
          shifts to column 10, one column off from the "Committer:" and "Data:"
          lines.
        - suggest-msgstr: "%sAutor:     %.*s <%.*s>"

    18. "'%s' is not a valid remote name"
        - score: 2
        - description: Terminology inconsistency and ambiguity: "nome remoto
          válido" can be misread as "valid remote name" (a name that is remote).
          The rest of the file consistently uses "nome de remoto" for "remote
          name" (5 occurrences, e.g. "nome de remoto inválido", "o nome de remoto
          gerado"), and "nome de X" is also the pattern used for "branch name",
          "ref name", "tag name".
        - suggest-msgstr: "'%s' não é um nome de remoto válido"

    19. "'%s' requires either no argument or a commit"
        - score: 2
        - description: Accuracy and grammar issue: "requires" is translated as
          "aceita" (accepts), while the sibling entries ("'%s' requires 0
          arguments", "'%s' requires a batch mode") consistently use "requer".
          Additionally, "aceita nenhum argumento" is ungrammatical in Portuguese:
          "nenhum" requires a negative verb form ("não aceita nenhum"); as
          written it parses awkwardly as "accepts none argument or one commit".
        - suggest-msgstr: "'%s' requer ou nenhum argumento ou um commit"

    20. "(mbox) Adding to: %s from line '%s'\\n"
        - score: 2
        - description: Terminology error: in git-send-email.perl this message is
          emitted inside the `elsif (/^To:\s+(.*)$/i)` branch, so "to:" names the
          To: email header, exactly like "cc:" in the sibling messages "(mbox)
          Adding cc: %s...", which keep "cc:" untranslated. Translating "to:" as
          the preposition "para" breaks the parallelism and makes the line read
          as "adding for %s" rather than "adding To: %s".
        - suggest-msgstr: "(mbox) Adicionando to: %s da linha '%s'\\n"

    21. "--atomic can only be used when fetching from one remote"
        - score: 2
        - description: Terminology inconsistency: the file's own glossary maps
          "fetch" to "fetch (fazer fetch)" and "fazer fetch" is used 22 times
          elsewhere in the file. This entry (and a few others outside this batch,
          e.g. "--stdin can only be used when fetching from one remote", "Could
          not fetch %s", "failed to fetch advertised bundles") renders the verb
          "fetch" as "buscar", which is also the translation used for unrelated
          verbs (e.g. "seek"). Brazilian users reading "buscar" may not realize
          this refers to the git fetch operation.
        - suggest-msgstr: "--atomic só pode ser usado ao fazer fetch de um único
          remoto"

    22. "--atomic can only be used when pushing to one remote"
        - score: 2
        - description: Terminology inconsistency: the file's own glossary maps
          "push" to "push (fazer push)" and "fazer push" is used 18 times
          elsewhere (e.g. "%-*s pushes to %s" -> "%-*s faz push para %s"). This
          entry renders "pushing" as "enviar", which elsewhere in the file
          translates unrelated verbs like "send". Meaning is understandable but
          inconsistent with the glossary.
        - suggest-msgstr: "--atomic só pode ser usado ao fazer push para um único
          remoto"

    23. "--delete only accepts plain target ref names"
        - score: 2
        - description: Terminology inconsistency: the glossary maps "ref" to
          "ref", and the sibling entries "'%s' is not a valid ref name" / "'%s'
          is not a valid refname" are translated as "não é um nome de ref
          válido". Here "ref names" becomes "nomes de referência", which in this
          file is reserved for the English word "reference" (e.g. "Ensures that a
          reference name is well formed").
        - suggest-msgstr: "--delete aceita apenas nomes de ref de destino simples"

    24. "--open-files-in-pager only works on the worktree"
        - score: 2
        - description: Gender inconsistency: the file's own glossary declares
          "worktree" feminine ("a worktree"), and 10+ other entries follow it
          ("da worktree", "na worktree atual", "uma worktree ausente, mas já
          registrada"). This entry uses the masculine contraction "no worktree".
        - suggest-msgstr: "--open-files-in-pager funciona apenas na worktree"

    25. "--progress can't be used with --incremental or porcelain formats"
        - score: 2
        - description: Accuracy issue: in the original, "--incremental or
          porcelain formats" means the --incremental option or porcelain formats
          (two different things: an option and a format kind). The translation
          "os formatos --incremental ou porcelain" recasts --incremental as one
          of the formats, which is misleading.
        - suggest-msgstr: "--progress não pode ser usado com --incremental ou com
          formatos porcelain"

    26. "--stdin can only be used when fetching from one remote"
        - score: 2
        - description: Terminology inconsistency: the glossary maps "fetch" to
          "fetch (fazer fetch)" and "fazer fetch" is used 22 times in this file.
          Translating "fetching" as "buscar" obscures the reference to the git
          fetch operation and collides with "buscar" used for unrelated verbs
          (e.g. "seek").
        - suggest-msgstr: "--stdin só pode ser usado ao fazer fetch de um único
          remoto"

    27. "-C requires a <directory>"
        - score: 2
        - description: Metavariable inconsistency: the header glossary states
          that by team decision metavariable names (<options>, <pathspec>,
          <commit>, ...) are kept in English to match the Git documentation, and
          all 23 other occurrences of <directory> in this file are left
          untranslated (e.g. "%s (or --work-tree=<directory>) not allowed...").
          This is the only entry where <directory> becomes <diretório>, breaking
          the documented convention.
        - suggest-msgstr: "-C requer um <directory>"

    28. "A tutorial introduction to Git"
        - score: 2
        - description: Naturalness issue: "introdução tutorial" is not idiomatic
          Brazilian Portuguese; it is a word-by-word calque of "tutorial
          introduction". The sibling guide descriptions use the natural order
          ("Um tutorial do núcleo do Git para desenvolvedores").
        - suggest-msgstr: "Um tutorial de introdução ao Git"

    29. "A tutorial introduction to Git: part two"
        - score: 2
        - description: Naturalness issue: same calque "introdução tutorial" as in
          "A tutorial introduction to Git"; not idiomatic pt-BR.
        - suggest-msgstr: "Um tutorial de introdução ao Git: parte dois"

    30. "Add file contents to the index"
        - score: 2
        - description: Style inconsistency: command descriptions from
          command-list.txt are translated in the imperative in 12+ entries of
          this file ("Remova arquivos...", "Registre alterações...", "Mostre os
          logs...", "Crie um repositório...", "Imprima linhas...", "Faça
          fetch..."), but this one and a few others ("Clonar um repositório...",
          "Aplicar uma série...") use the infinitive. The near-duplicate msgid
          "Add file contents to the staging area" is already imperative
          ("Adicione o conteúdo do arquivo à área de preparação"), so the two
          visibly disagree in "git help" output.
        - suggest-msgstr: "Adicione o conteúdo do arquivo ao índice"

    31. "An alternate computed from a superproject's alternate is invalid.\\nTo
          allow Git to clone without an alternate in such a case,
          set\\nsubmodule.alternateErrorStrategy to 'info' or, equivalently,
          clone with\\n'--reference-if-able' instead of '--reference'."
        - score: 2
        - description: Naturalness issue: "alternativo" is an adjective used here
          as a bare noun ("Um alternativo ... do alternativo ... sem um
          alternativo"), which is not idiomatic. The file itself translates
          "alternate object stores" as "armazenamentos de objetos alternativos";
          using the full noun phrase keeps the sentence grammatical and
          consistent.
        - suggest-msgstr: "Um armazenamento alternativo calculado a partir do
          armazenamento alternativo de um superprojeto é inválido.\\nPara
          permitir que o Git faça clone sem um armazenamento alternativo nesse
          caso, defina\\nsubmodule.alternateErrorStrategy como 'info' ou,
          equivalentemente, faça o clone com\\n'--reference-if-able' em vez de
          '--reference'."

    32. "Annotate file lines with commit information"
        - score: 2
        - description: Style inconsistency: same as other command-list.txt
          descriptions, this file predominantly uses the imperative mood
          ("Remova", "Registre", "Mostre", "Crie", "Imprima", "Adicione"); this
          entry uses the infinitive "Anotar".
        - suggest-msgstr: "Anote as linhas do arquivo com informações do commit"

    33. "Applied patch to '%s' with conflicts.\\n"
        - score: 2
        - description: Inconsistent with its two siblings, which translate the
          same "Applied patch (to) ..." pattern as a passive clause: "Applied
          patch %s cleanly." -> "Patch %s aplicado com sucesso." and "Applied
          patch to '%s' cleanly.\n" -> "Patch aplicado a '%s' com sucesso.\n".
          The fronted participle without an auxiliary ("Aplicado patch em ...")
          is also ungrammatical in pt_BR, and it uses "em" where the sibling uses
          "a".
        - suggest-msgstr: "Patch aplicado a '%s' com conflitos.\\n"

    34. "Apply a patch to files and/or to the index"
        - score: 2
        - description: Command descriptions (shown by "git help -a", from
          command-list.h) mix two moods for the same class of English base-form
          descriptions: imperative 49 times ("Remova...", "Verifique...",
          "Crie...", "Mostre...") vs infinitive 25 times ("Aplicar...",
          "Clonar...", "Verificar...", "Copiar..."). A clear symptom: "Add file
          contents to the index" -> "Adicionar conteúdo do arquivo ao índice"
          (infinitive) while its near-duplicate "Add file contents to the staging
          area" -> "Adicione o conteúdo do arquivo à área de preparação"
          (imperative). Suggest unifying on the dominant imperative mood; the
          other infinitive command descriptions in this batch ("Apply a series of
          patches from a mailbox", "Check object existence or emit object
          contents", "Clone a repository into a new directory", "Collect
          information for user to file a bug report", "Copy files from the index
          to the working tree", "Compare a tree to the working tree or index")
          should follow. The 8 entries whose English source is 3rd person (e.g.
          "Compares files in the working tree and the index") consistently use pt
          3rd person and are fine.
        - suggest-msgstr: "Aplique um patch a arquivos e/ou ao índice"

    35. "Automatic merge went well; stopped before committing as requested\\n"
        - score: 2
        - description: Unidiomatic phrasing: "ocorreu bem" is not natural
          Brazilian Portuguese for "went well" ("foi bem-sucedido"/"deu certo"
          would be), and "parado antes do commit" is a participle without an
          auxiliary, a calque of "stopped before committing" that reads as a
          dangling clause.
        - suggest-msgstr: "O merge automático foi bem-sucedido; interrompido
          antes do commit, como solicitado\\n"

    36. "Bisecting: %d revision left to test after this %s\\n"
        - score: 2
        - description: The progress prefix "Bisecting:" is left untranslated,
          while every other progress prefix in the file is translated as a gerund
          ("Verificando", "Clonando", "Aplicando", "Comprimindo", "Coletando",
          "Empacotando"). The glossary keeps "bisect" as a noun, and the gerund
          form "Fazendo bisect:" preserves the term while following the file
          convention. The third occurrence, "Bisecting: a merge base must be
          tested\n", should follow.
        - msgid-plural: "Bisecting: %d revisions left to test after this %s\\n"
        - suggest-msgstr: [0]="Fazendo bisect: %d revisão restante para testar
          após este %s\\n", [1]="Fazendo bisect: %d revisões restantes para
          testar após este %s\\n"

    37. "CA path \\\"%s\\\" does not exist"
        - score: 2
        - description: The English message starts with a capital letter and is a
          standalone die() message (git-send-email.perl:1576). The file
          convention mirrors the source capitalization for standalone error
          sentences (e.g. "Falha de autenticação para '%s'", "Arquivo MERGE_HEAD
          corrompido (%s)"); lowercase starts only occur when the English msgid
          itself starts lowercase or with a placeholder. This is the only entry
          in this batch violating that convention (a few similar cases exist
          outside the batch: "HEAD of working tree %s is not updated", "MIDX %s
          must be an ancestor of %s", "MIDX compaction endpoints must be unique").
        - suggest-msgstr: "O caminho da CA \\\"%s\\\" não existe"

    38. "CONFLICT (rename/rename): %s renamed to %s in %s and to %s in %s."
        - score: 2
        - description: The verb-pair conflict type labels are rendered as
          infinitives in the sibling entries ("modify/delete" ->
          "modificar/excluir", "rename/delete" -> "renomear/excluir"), but this
          one uses nouns ("renomeação/renomeação"), breaking the label family
          convention.
        - suggest-msgstr: "CONFLITO (renomear/renomear): %s renomeado para %s em
          %s e para %s em %s."

    39. "Cannot do %s reset with paths."
        - score: 2
        - description: The %s placeholder is filled with the reset mode name
          ("soft"/"mixed"/"hard", from reset_type_names in builtin/reset.c), so
          the rendered message reads "Não é possível redefinir soft com
          caminhos." — broken Portuguese ("redefinir soft"). The sibling "Cannot
          do a %s reset in the middle of a merge." has the same problem. The file
          elsewhere keeps the noun with a postposed modifier, e.g. "%s reset is
          not allowed in a bare repository" -> "o reset %s não é permitido em um
          repositório bare".
        - suggest-msgstr: "Não é possível fazer um reset %s com caminhos."

    40. "Cannot fetch both %s and %s to %s"
        - score: 2
        - description: Two deviations in one entry. (1) "fetch" is translated as
          "buscar", violating the glossary rule "fetch -> fetch (fazer fetch)";
          the file uses "fazer fetch" 22 times elsewhere. (2) Wrong tense: the
          file consistently renders "Cannot ..." as present "Não é possível ..."
          (29 entries) and reserves past "Não foi possível ..." for "Could not
          ..." (34 entries); this is the only "Cannot" entry rendered in the past
          tense.
        - suggest-msgstr: "Não é possível fazer fetch de %s e %s para %s"

    41. "Cannot prepare timestamp regexp %s"
        - score: 2
        - description: "timestamp" is kept untranslated everywhere else in the
          file (7+ entries: "não é um timestamp válido", "timestamp inválido",
          "usar o timestamp atual para a data do autor", "show raw timestamp",
          etc.); this is the only entry translating it as "carimbo de data/hora".
          Terminology inconsistency.
        - suggest-msgstr: "Não é possível preparar a regexp do timestamp %s"

    42. "Cannot switch branch to a non-commit '%s'"
        - score: 2
        - description: Accuracy: "a non-commit '%s'" means "%s which is not a
          commit object", but "um '%s' sem commit" reads as "a '%s' without a
          commit" (something missing a commit), which is a different meaning. The
          sibling "Bad rev input (not a commit): %s" correctly uses "não é um
          commit".
        - suggest-msgstr: "Não é possível mudar o branch para um '%s' que não é
          um commit"

    43. "Changes not staged for commit:"
        - score: 2
        - description: Terminology inconsistency for "changes"/"unstaged
          changes": the git status header family uses "Mudanças" ("Changes not
          staged for commit:", "Changes to be committed:", "Submodule changes to
          be committed:", "Changes from %s to %s:"), while the same concept
          elsewhere uses "Alterações" ("Changes to %s:", "Unstaged changes after
          reset:", "Unstaged changes after updating the index:", "You have
          unstaged changes."). "Alterações" dominates the whole file, so a
          Brazilian user sees "Mudanças não preparadas para commit:" in git
          status but "Alterações não preparadas após o reset:" in git reset for
          the same concept. Suggest standardizing the status headers on
          "Alterações"; the other three headers in this family should follow.
        - suggest-msgstr: "Alterações não preparadas para commit:"

    44. "Clone succeeded, but checkout failed.\\nYou can inspect what was checked
          out with 'git status'\\nand retry with 'git restore --source=HEAD
          :/'\\n"
        - score: 2
        - description: "what was checked out" is translated as "o que foi
          extraído", deviating from the glossary ("checkout -> checkout (fazer
          checkout)") and from the file-wide convention: 10+ entries keep the
          term ("fazer checkout de ...", "em checkout", e.g. "'%s' não tem um
          commit em checkout", "não é possível fazer fetch para um branch em
          checkout"). "extraído" (extracted) is the only outlier and may confuse
          users looking for "checkout" in the documentation.
        - suggest-msgstr: "A clonagem foi bem-sucedida, mas o checkout
          falhou.\\nVocê pode inspecionar o que está em checkout com 'git
          status'\\ne tentar novamente com 'git restore --source=HEAD :/'\\n"

    45. "Could not execute the todo command\\n\\n    %.*s\\nIt has been
          rescheduled; To edit the command before continuing, please\\nedit the
          todo list first:\\n\\n    git rebase --edit-todo\\n    git rebase
          --continue\\n"
        - score: 2
        - description: "the todo command" -> "o comando todo" is ambiguous in
          Portuguese: "todo" is also the adjective "whole/all", so the sentence
          can be misread as "the entire command failed to execute". Since this
          same entry translates "todo list" as "lista de tarefas (todo list)",
          quoting the term removes the ambiguity.
        - suggest-msgstr: "Não foi possível executar o comando \\\"todo\\\"\\n\\n
          %.*s\\nEle foi reagendado; Para editar o comando antes de continuar,
          por favor\\nedite a lista de tarefas (todo list) primeiro:\\n\\n    git
          rebase --edit-todo\\n    git rebase --continue\\n"

    46. "Could not fetch %s"
        - score: 2
        - description: "fetch" is translated as "buscar", violating the glossary
          rule "fetch -> fetch (fazer fetch)"; the file uses "fazer fetch" 22
          times elsewhere (e.g. the sibling "Could not get fetch map for refspec
          %s" correctly keeps "mapa de fetch"). The tense is correct here ("Could
          not" -> "Não foi possível"); only the terminology deviates.
        - suggest-msgstr: "Não foi possível fazer fetch de %s"

    47. "Display data in columns"
        - score: 2
        - description: Command descriptions from command-list.h mix imperative
          and infinitive moods for the same class of English base-form
          descriptions (imperative 49 vs infinitive 25 file-wide). This batch
          contains 12 infinitive outliers: "Display data in columns" (this
          entry), "Display gitattributes information", "Count unpacked number of
          objects and their disk consumption", "Create a new commit object",
          "Create an archive of files from a named tree", "Debug gitignore /
          exclude files", "Download missing objects in a partial clone", "Emit
          [broken] object attributes", "Emit object (blob or tree) with
          conversion or filter (stand-alone, or with batch)", "Export a single
          commit to a CVS checkout", "Find commits yet to be applied to
          upstream", "Find redundant pack files". The "Display" family is split
          within itself ("Display help information about Git" -> "Exiba..." and
          "Display version information about Git" -> "Exiba..." are imperative),
          as is the "Download" family ("Download objects and refs from another
          repository" -> "Baixe..." is imperative). Suggest unifying on the
          dominant imperative mood.
        - suggest-msgstr: "Exiba dados em colunas"

    48. "Dry-Sent %s"
        - score: 2
        - description: Word order: in git-send-email.perl the %s is the message
          subject printed at the end (printf("Dry-Sent %s", $subject)), so the
          rendered line is "Enviado de forma simulada <subject>", with the
          subject dangling after a long adverbial phrase. The companion "Dry-OK.
          Log says:" is already rendered with "Simulação" ("Simulação OK. O log
          diz:"), so the compact parenthesized form matches the established style.
        - suggest-msgstr: "Enviado %s (simulação)"

    49. "EOF in data (%<PRIuMAX> bytes remaining)"
        - score: 2
        - description: Grammar: "bytes restando" uses the gerund of "restar"
          where a postposed adjective is required ("bytes restantes"). The file
          itself uses the correct form everywhere else ("%d revisões restantes",
          "(%<PRIuMAX> comandos restantes)", "os commits restantes"). The sibling
          entry "EOF in data (%lu bytes remaining)" has the same error and should
          be fixed together.
        - suggest-msgstr: "EOF nos dados (%<PRIuMAX> bytes restantes)"

    50. "EXPERIMENTAL: Pretty format revisions on demand"
        - score: 2
        - description: Description of git-format-rev (command-list.h). "Pretty
          format" is a technical term in Git (the --pretty format family, as in
          "pretty-print"), but "amigavelmente" ("in a friendly manner")
          mistranslates it as friendliness, losing the technical meaning
          entirely. Keeping "pretty format" as a term matches the glossary's
          policy of keeping Git concepts that users read in the documentation.
        - suggest-msgstr: "EXPERIMENTAL: Formate revisões em pretty format sob
          demanda"

    51. "Expected git repo version <= %d, found %d"
        - score: 2
        - description: Gender agreement: "found %d" refers back to "versão"
          (feminine), so the participle must be "encontrada", not "encontrado".
          The first participle already agrees ("Esperada versão ..."), making the
          mismatch visible in the same sentence.
        - suggest-msgstr: "Esperada versão do repositório git <= %d, encontrada
          %d"

    52. "Failed to update main cache tree"
        - score: 2
        - description: Terminology: "cache tree" (the index cache-tree extension)
          is kept in English in the four sibling entries ("não deve estar na
          cache-tree", "ponteiro sha1 inválido no cache-tree de %s", "Verificando
          cache tree de %s", "a cache-tree para o caminho %.*s não corresponde").
          "a tree do cache principal" is the only entry that breaks the term
          apart into a Portuguese phrase, hiding the connection to the cache-tree
          concept.
        - suggest-msgstr: "Falha ao atualizar a cache tree principal"

    53. "Fetching objects"
        - score: 2
        - description: Inconsistent translation of the fetch verb in
          gerund/participle contexts: four sibling messages keep the English term
          ('Fetching %s' -> 'Fazendo fetch de %s', 'Fetching submodule...' ->
          'Fazendo fetch do submódulo', 'fetching a group...' -> 'fazer fetch de
          um grupo'), while two messages in the file translate it as 'buscar'
          (this one and 'fetching ref %s failed' -> 'falha ao buscar a ref %s').
          The glossary form is 'fazer fetch'.
        - suggest-msgstr: "Fazendo fetch de objetos"

    54. "If you are sure you want to delete it, run 'git branch -D %s'"
        - score: 2
        - description: Grammar (regência): "tem certeza que" should be "tem
          certeza de que" in written Brazilian Portuguese; the file itself uses
          the correct form in "Tem certeza de que deseja usar <%s> [y/N]? " and
          "não podemos ter certeza de que o primeiro commit '%s' está entre ...",
          making this the only outlier.
        - suggest-msgstr: "Se você tem certeza de que deseja excluí-lo, execute
          'git branch -D %s'"

    55. "Input ignore patterns>> "
        - score: 2
        - description: Grammar: "padrões de ignorar" uses a bare infinitive as a
          noun complement, which is not idiomatic Portuguese ("patterns of
          to-ignore"). Prompt from the interactive "git clean -i" filter mode;
          "padrões para ignorar" (patterns to ignore) is the natural construction.
        - suggest-msgstr: "Inserir padrões para ignorar>> "

    56. "Invalid ignored mode '%s'"
        - score: 2
        - description: Parallelism: the sibling option-value error "Invalid
          untracked files mode '%s'" is translated as "Modo de arquivos não
          rastreados inválido '%s'" (mode of untracked files). "Modo de
          ignorados" drops the noun "arquivos" ("mode of ignored [ones]"), which
          reads as incomplete; both entries refer to git status option modes
          (--ignored=<mode>, --untracked-files=<mode>).
        - suggest-msgstr: "Modo de arquivos ignorados inválido '%s'"

    57. "Low-level Commands / Syncing Repositories"
        - score: 2
        - description: Category heading shown by "git help -a" (command-list.h
          CAT_ groups). The three sibling headings are translated as noun phrases
          ("Internal Helpers" -> "Auxiliares Internos", "Interrogators" ->
          "Interrogadores", "Manipulators" -> "Manipuladores"), but this one uses
          a gerund ("Sincronizando Repositórios"), reading as a verb phrase
          rather than a category name. A nominal form keeps the four headings
          parallel.
        - suggest-msgstr: "Comandos de Baixo Nível / Sincronização de
          Repositórios"

    58. "MIDX %s must be an ancestor of %s"
        - score: 2
        - description: Capitalization: the English message starts with a capital
          letter and is a standalone die() sentence; the file convention mirrors
          the source capitalization (e.g. the sibling "MIDX does not contain the
          BTMP chunk" -> "MIDX não contém o chunk BTMP" starts uppercase). This
          entry starts with lowercase "o", and two more entries in this batch
          share the same deviation: "MIDX compaction endpoints must be unique" ->
          "os endpoints de compactação do MIDX devem ser únicos" and "HEAD of
          working tree %s is not updated" -> "o HEAD da árvore de trabalho %s não
          está atualizado" ("CA path \"%s\" does not exist" in batch 4 is the
          same family).
        - suggest-msgstr: "O MIDX %s deve ser um ancestral de %s"

    59. "Manage multiple working trees"
        - score: 2
        - description: Command descriptions from command-list.h mix imperative
          and infinitive moods for the same class of English base-form
          descriptions (imperative 49 vs infinitive 25 file-wide). This batch
          contains 9 infinitive outliers: "Manage multiple working trees" (this
          entry), "Manage set of tracked repositories", "Get and set repository
          or global options", "Import a GNU Arch repository into Git", "Include
          blobs from boundary commits in the backfill", "List references in a
          local repository", "List references in a remote repository", "List,
          create, or delete branches", "Move objects and refs by archive". The
          "Manage" family is split within itself: "Manage reflog information" ->
          "Gerencie informações do reflog" is imperative. Suggest unifying on the
          dominant imperative mood.
        - suggest-msgstr: "Gerencie múltiplas árvores de trabalho"

    60. "Need to specify how to reconcile divergent branches."
        - score: 2
        - description: The sister messages "Need a repository to create a
          bundle." and "Need a repository to unbundle." are rendered with the
          auxiliary "É necessário um repositório ..."; this one drops the
          auxiliary ("Necessário especificar ..."), leaving a telegram-style
          sentence inconsistent with its own family.
        - suggest-msgstr: "É necessário especificar como reconciliar branches
          divergentes."

    61. "No paths with --include/--only does not make sense."
        - score: 2
        - description: The literal rendering creates a confusing double negative:
          'Nenhum caminho com --include/--only não faz sentido' ('no path ...
          does not make sense'). The source (builtin/commit.c) reports that using
          --include/--only without specifying any paths makes no sense; the
          current wording can be misread as the opposite statement. Suggest
          rephrasing.
        - suggest-msgstr: "Usar --include/--only sem caminhos não faz sentido."

    62. "No valid patches in input (allow with \\\"--allow-empty\\\")"
        - score: 2
        - description: The parenthetical hint '(allow with ...)' is an imperative
          suggestion addressed to the user, like the '(use ...)' hints that this
          file consistently renders with the imperative (e.g. '(use \"git add
          <file>...\" para incluir no que será commitado)'). Here the infinitive
          'permitir' is used instead. Suggest '(permita com ...)'.
        - suggest-msgstr: "Nenhum patch válido na entrada (permita com
          \\\"--allow-empty\\\")"

    63. "Not a valid ref: %s"
        - score: 2
        - description: Two consistency problems: (1) the translation starts
          lowercase although the msgid starts capitalized and every sibling error
          message begins with a capital letter; (2) the glossary and the rest of
          the file keep 'ref' untranslated ('No such ref: %s' -> 'Ref
          inexistente: %s', 'Nenhuma ref local ou remota existe...'), but this
          entry expands it to 'referência'. Suggest 'Ref inválida: %s'.
        - suggest-msgstr: "Ref inválida: %s"

    64. "Not all child objects of %s are reachable"
        - score: 2
        - description: Terminology consistency: the file predominantly translates
          reachable/unreachable with the 'alcançável/inalcançável' family (22
          lines, e.g. "blob '%s' não alcançável a partir de HEAD", 'o commit %s
          não está marcado como alcançável'), while this entry uses 'acessíveis'
          (the 'acessível' family has only 6 lines file-wide). The same batch
          also contains 'Prune all unreachable objects from the object database'
          -> 'Remova todos os objetos inacessíveis do banco de dados de objetos'.
          Suggest aligning on the dominant 'alcançável' family.
        - suggest-msgstr: "Nem todos os objetos filhos de %s são alcançáveis"

    65. "Note: Fast-forwarding submodule %s to %s"
        - score: 2
        - description: The glossary keeps 'fast-forward' untranslated, and so do
          the other 45 occurrences in the file (e.g. 'Not possible to
          fast-forward, aborting.' -> 'Não é possível fazer fast-forward,
          abortando.', also in this batch). This is the only entry that
          translates the term as 'Avanço rápido', a one-off that breaks the
          glossary rule and file-wide consistency. The verb pattern used
          elsewhere is 'fazer fast-forward'.
        - suggest-msgstr: "Nota: Fazendo fast-forward do submódulo %s para %s"

    66. "Please stage your changes to .gitmodules or stash them to proceed"
        - score: 2
        - description: The glossary maps stage (v.) to 'preparar' and keeps
          'stage' untranslated only as a noun ('no stage', 'remover do stage').
          This entry invents the hybrid 'área de stage' (sole occurrence in the
          file) and renders the verb 'stage' as 'adicione ... à área de stage'.
          Also 'stash them' drops the object. Suggest using the glossary verb.
        - suggest-msgstr: "Por favor, prepare suas alterações do .gitmodules ou
          faça stash delas para prosseguir"

    67. "Provide contents or details of repository objects"
        - score: 2
        - description: Command descriptions from command-list.h mix imperative
          and infinitive moods for the same class of English base-form
          descriptions (imperative 49 vs infinitive 25 file-wide). This batch
          contains 3 infinitive outliers: 'Provide contents or details of
          repository objects' (this entry), 'Restrict the missing objects to the
          current sparse-checkout' -> 'Restringir os objetos ausentes ao
          sparse-checkout atual', and 'Retrieve and store user credentials' ->
          'Recuperar e armazenar credenciais de usuário'. The 'Retrieve' family
          is split within itself: 'Retrieve information about the repository' ->
          'Recupere informações sobre o repositório' is imperative. Suggest
          unifying on the dominant imperative mood.
        - suggest-msgstr: "Forneça conteúdo ou detalhes dos objetos do
          repositório"

    68. "Reverting is not possible because you have unmerged files."
        - score: 2
        - description: The glossary maps revert to 'fazer revert' (English term
          kept), and the sibling sequencer messages follow it: 'Cherry-picking is
          not possible because you have unmerged files.' -> 'Não é possível fazer
          cherry-pick porque você tem arquivos não mesclados.' and 'Committing is
          not possible because you have unmerged files.' -> 'Não é possível fazer
          commit porque você tem arquivos não mesclados.'. This entry alone uses
          the generic verb 'reverter', making it the odd one out in the family.
        - suggest-msgstr: "Não é possível fazer revert porque você tem arquivos
          não mesclados."

    69. "Rewrite branches"
        - score: 2
        - description: Command descriptions from command-list.h mix imperative
          and infinitive moods for the same class of English base-form
          descriptions (imperative 49 vs infinitive 25 file-wide). This batch
          contains 4 infinitive outliers: 'Rewrite branches' (this entry), 'Show
          canonical names and email addresses of contacts' -> 'Mostrar nomes e
          endereços...', 'Show what revision and author last modified each line
          of a file' -> 'Mostrar qual revisão e autor...', and 'Switch branches'
          -> 'Alternar entre branches'. The 'Show' family is heavily split (8
          imperative 'Mostre...' entries in this batch alone vs these 2
          infinitive ones), and 'Switch branches' contradicts its own long
          description 'Switch branches or restore working tree files' -> 'Alterne
          entre branches ou restaure...'. Suggest unifying on the dominant
          imperative mood.
        - suggest-msgstr: "Reescreva branches"

    70. "Skipping unmerged submodule %s"
        - score: 2
        - description: Terminology consistency: 'unmerged' is translated with the
          'não mesclado(s)' family in 9 places ('Não é possível fazer
          cherry-pick/commit/merge/pull/rebase porque você tem arquivos não
          mesclados.', 'Caminhos não mesclados:', 'não é possível alterar
          .gitmodules não mesclado'), but this entry alone renders it as 'sem
          merge' ('submodule without merge'). Suggest 'Ignorando submódulo não
          mesclado %s'.
        - suggest-msgstr: "Ignorando submódulo não mesclado %s"

    71. "Staged '%s' using previous resolution."
        - score: 2
        - description: The glossary maps 'staged' to 'preparado', so the
          parenthetical English echo '(staged)' is redundant: the term is already
          translated and the echo only confuses. It also breaks the parallel with
          the sibling rerere message 'Resolved '%s' using previous resolution.'
          -> 'Resolvido '%s' usando resolução anterior.', which leads with the
          past participle and has no parenthetical. Suggest following the sibling
          structure.
        - suggest-msgstr: "Preparado '%s' usando resolução anterior."

    72. "Support for '%s=auto' is deprecated and will be removed in Git 3.0"
        - score: 2
        - description: Consistency in the 'deprecated' family: the dominant
          rendering is 'obsoleto' (6 lines: '--empty=ask is deprecated' -> 'está
          obsoleto', "'git rerere forget' without paths is deprecated" -> 'é
          obsoleto', 'alias for --log (deprecated)' -> 'obsoleto',
          'core.fsyncObjectFiles is deprecated' -> 'obsoleto', plus the batch-10
          entries). This entry and its sibling 'Support for '%s=auto' has been
          removed...' use 'descontinuado', a one-off family of 2. (Batch-8 entry,
          reported here during follow-up verification after the family split was
          noticed in batch 10.) Suggest 'é obsoleto'.
        - suggest-msgstr: "O suporte para '%s=auto' é obsoleto e será removido no
          Git 3.0"

    73. "The current branch %s has no upstream branch.\\nTo push the current
          branch and set the remote as upstream, use\\n\\n    git push
          --set-upstream %s %s\\n%s"
        - score: 2
        - description: The glossary maps push (v.) to 'fazer push', and the
          sibling push hint in this same batch ('The upstream branch of your
          current branch does not match...To push to the upstream branch on the
          remote, use' -> 'Para fazer push para o branch upstream...') follows
          it. This entry alone paraphrases the verb as 'enviar' ('Para enviar o
          branch atual...'); it is the only push-sense 'enviar' in the file.
          Suggest 'Para fazer push do branch atual...'.
        - suggest-msgstr: "O branch atual %s não possui um branch
          upstream.\\nPara fazer push do branch atual e definir o remoto como
          upstream, use\\n\\n    git push --set-upstream %s %s\\n%s"

    74. "The destination you provided is not a full refname (i.e.,\\nstarting
          with \\\"refs/\\\"). We tried to guess what you meant by:\\n\\n-
          Looking for a ref that matches '%s' on the remote side.\\n- Checking if
          the <src> being pushed ('%s')\\n  is a ref in
          \\\"refs/{heads,tags}/\\\". If so we add a corresponding\\n
          refs/{heads,tags}/ prefix on the remote side.\\n\\nNeither worked, so
          we gave up. You must fully qualify the ref."
        - score: 2
        - description: The glossary keeps 'ref' untranslated, and the established
          rendering of 'refname' is 'nome de ref' ('\"%s\" is not a valid
          refname' -> '\"%s\" não é um nome de ref válido'). This message instead
          uses 'nome de referência completo' for 'full refname' and 'referência'
          for the three occurrences of the bare word 'ref' ('a ref that matches',
          'is a ref in', 'qualify the ref'). Translating the full English word
          'reference(s)' as 'referência' is correct and used elsewhere ('%s is
          not a valid reference' -> 'não é uma referência válida'); the problem
          is only the abbreviated 'ref' and 'refname'. Suggest keeping 'ref'.
        - suggest-msgstr: "O destino fornecido não é um nome de ref completo (ou
          seja,\\ncomeçando com \\\"refs/\\\"). Tentamos adivinhar o que você
          quis dizer:\\n\\n- Procurando por uma ref que corresponda a '%s' no
          lado remoto.\\n- Verificando se o <src> sendo enviado ('%s')\\n  é uma
          ref em \\\"refs/{heads,tags}/\\\". Se sim, adicionamos o prefixo\\n
          refs/{heads,tags}/ correspondente no lado remoto.\\n\\nNenhum dos dois
          funcionou, então desistimos. Você deve qualificar totalmente a ref."

    75. "There are no candidates for merging among the refs that you just
          fetched."
        - score: 2
        - description: Grammar (regência): the relative clause 'as refs que você
          acabou de fazer o fetch' is ungrammatical — 'fazer fetch' cannot take
          'as refs' as its object through the relative pronoun 'que' (it reads as
          'the refs that you just did the fetch'); the correct construction is
          'as refs das quais você acabou de fazer fetch'. The sibling message
          'There is no candidate for rebasing against among the refs that you
          just fetched.' -> 'Não há nenhum candidato para fazer o rebase entre as
          refs que você acabou de fazer o fetch.' has the same problem.
        - suggest-msgstr: "Não há candidatos para merge entre as refs das quais
          você acabou de fazer fetch."

    76. "There are too many unreachable loose objects; run 'git prune' to remove
          them."
        - score: 2
        - description: Two terminology deviations in one entry: (1) the glossary
          maps 'loose object' to 'objeto solto' and the file follows it elsewhere
          ('corrupt loose object' -> 'objeto solto corrompido', 'loose object
          file' -> 'arquivo de objeto solto'), but here 'loose objects' is left
          in English; (2) 'unreachable' is rendered as 'inacessíveis' while the
          dominant file-wide family is 'inalcançáveis' (22 lines, e.g. 'Prune all
          unreachable objects' in batch 7 was reported for the same deviation).
          Suggest 'Existem muitos objetos soltos inalcançáveis; ...'.
        - suggest-msgstr: "Existem muitos objetos soltos inalcançáveis; execute
          'git prune' para removê-los."

    77. "Total %<PRIu32> (delta %<PRIu32>), reused %<PRIu32> (delta %<PRIu32>),
          pack-reused %<PRIu32> (from %<PRIuMAX>)"
        - score: 2
        - description: 'pack-reused' is a single hyphenated counter (objects
          reused from a packfile), but the translation splits it into 'pack
          reutilizados', which reads as 'packs that were reused' (the pack as the
          object being reused) and drops the hyphen. The preceding counter
          'reused' is already rendered 'reutilizados', so the distinction between
          the two counters collapses. Suggest keeping the compound, e.g.
          'pack-reused %<PRIu32>'.
        - suggest-msgstr: "Total %<PRIu32> (delta %<PRIu32>), reutilizados
          %<PRIu32> (delta %<PRIu32>), pack-reused %<PRIu32> (de %<PRIuMAX>)"

    78. "Update auxiliary info file to help dumb servers"
        - score: 2
        - description: Terminology consistency: 'dumb' refers to the dumb HTTP
          protocol, and the only other occurrence in the file keeps it
          untranslated ('dumb http transport does not support shallow
          capabilities' -> 'o transporte dumb http não suporta capacidades
          shallow'). Translating it here as 'servidores burros' makes the two
          messages describe the same concept with different vocabularies. Suggest
          keeping 'dumb' ('servidores dumb').
        - suggest-msgstr: "Atualize o arquivo de informações auxiliares para
          ajudar servidores dumb"

    79. "Use NUL for input and output termination"
        - score: 2
        - description: Command descriptions from command-list.h mix imperative
          and infinitive moods for the same class of English base-form
          descriptions (imperative 49 vs infinitive 25 file-wide). This batch
          contains 5 infinitive outliers: 'Use NUL for input and output
          termination' (this entry), 'Use NUL for input termination' -> 'Usar NUL
          para terminação de entrada', 'Use NUL for output termination' -> 'Usar
          NUL para terminação de saída', 'Use binary search to find the commit
          that introduced a bug' -> 'Usar busca binária...', and 'Write and
          verify Git commit-graph files' -> 'Escrever e verificar...'. The
          'Write' family is split within itself: 'Write and verify
          multi-pack-indexes' -> 'Escreva e verifique multi-pack-indexes' is
          imperative. Suggest unifying on the dominant imperative mood.
        - suggest-msgstr: "Use NUL para terminação de entrada e saída"

    80. "We are not bisecting."
        - score: 2
        - description: The glossary maps bisect to 'fazer bisect' (verbal
          construction), and the same batch renders 'You are currently bisecting,
          started from branch...' -> 'fazendo bisect'. Both 'We are not
          bisecting.' and 'We are not bisecting.\n' (same batch) use the noun-ish
          'estamos em um bisect' ('we are in a bisect'), which is not idiomatic
          and drops the glossary verb. Suggest 'Não estamos fazendo bisect.'
        - suggest-msgstr: "Não estamos fazendo bisect."

    81. "Would delete branch %s (was %s).\\n"
        - score: 2
        - description: Gender agreement: the glossary explicitly assigns the
          masculine gender to 'branch' ('o branch'), and the file follows it
          everywhere else ('um branch que ainda não nasceu', 'Nenhum branch de
          origem possível'). This entry (and its sibling 'Would delete
          remote-tracking branch %s (was %s).\n' -> 'Excluiria a branch de
          rastreamento remoto %s (era %s).\n' in the same batch) uses the
          feminine 'a branch'. Suggest 'o branch'.
        - suggest-msgstr: "Excluiria o branch %s (era %s).\\n"

    82. "You are currently reverting commit %s."
        - score: 2
        - description: The glossary maps revert to 'fazer revert' (English term
          kept), and every sibling in the 'You are currently ...' status family
          follows the pattern with the English term: 'fazendo bisect', 'fazendo
          cherry-pick', 'fazendo rebase'. This entry alone invents the gerund
          'revertendo'. Related batch-7 finding: 'Reverting is not possible...'
          -> 'reverter'. Suggest 'fazendo revert do commit %s'.
        - suggest-msgstr: "Você está atualmente fazendo revert do commit %s."

    83. "You are currently splitting a commit during a rebase."
        - score: 2
        - description: Style consistency within the 'You are currently ...'
          status family: all siblings open with 'Você está atualmente...'
          ('fazendo bisect', 'fazendo cherry-pick', 'editando um commit',
          'fazendo rebase', 'dividindo um commit enquanto faz o rebase do
          branch...'); this is the only entry that front-loads the adverbial 'No
          momento, você está...' (sole occurrence file-wide). Suggest matching
          the family opening.
        - suggest-msgstr: "Você está atualmente dividindo um commit durante um
          rebase."

    84. "You can amend the commit now, with\\n\\n  git commit --amend
          %s\\n\\nOnce you are satisfied with your changes, run\\n\\n  git rebase
          --continue\\n"
        - score: 2
        - description: The glossary maps amend to 'fazer amend' (English term
          kept), and this batch alone shows the pattern seven times ('não é
          possível fazer amend' x5, 'Você não tem nada para fazer amend.', 'pediu
          para fazer um amend no commit mais recente'). This entry paraphrases
          the verb as 'alterar o commit'; the sibling hint 'Warning: commit
          message did not conform to UTF-8...You may want to amend it after
          fixing the message' -> 'alterá-la' drifts the same way. Suggest 'fazer
          amend'.
        - suggest-msgstr: "Você pode fazer amend no commit agora, com\\n\\n  git
          commit --amend %s\\n\\nAssim que estiver satisfeito com as suas
          alterações, execute\\n\\n  git rebase --continue\\n"

    85. "You seem to have moved HEAD since the last 'am' failure.\\nNot rewinding
          to ORIG_HEAD"
        - score: 2
        - description: Consistency in the 'rewind' family: the other occurrences
          render it as 'retroceder/retrocedendo' ('First, rewinding head to
          replay your work...' -> 'Primeiro, retrocedendo o head...', and the
          sibling in this batch 'You seem to have moved HEAD. Not rewinding,
          check your HEAD!' -> 'Não retrocedendo, verifique seu HEAD!'). This
          entry alone uses 'rebobinando' ('rewinding' as in tape rewinding), a
          one-off in the family.
        - suggest-msgstr: "Parece que você moveu o HEAD desde a última falha do
          'am'.\\nNão retrocedendo para ORIG_HEAD"

    86. "[GLE %ld] health thread could not open '%ls'"
        - score: 2
        - description: Consistency in the 'Could not' family: the established
          rendering is 'Não foi possível' (34 lines file-wide), including the
          sibling fsmonitor GLE messages in this very batch ('[GLE %ld] could not
          convert path to UTF-8', '[GLE %ld] could not get longname', '[GLE %ld]
          could not watch'). This is the only entry that switches to 'não
          conseguiu'. Suggest 'não foi possível abrir'.
        - suggest-msgstr: "[GLE %ld] a thread de integridade não foi possível
          abrir '%ls'"

    87. "\\nIf you are planning on basing your work on an upstream\\nbranch that
          already exists at the remote, you may need to\\nrun \\\"git fetch\\\"
          to retrieve it.\\n\\nIf you are planning to push out a new local branch
          that\\nwill track its remote counterpart, you may want to use\\n\\\"git
          push -u\\\" to set the upstream config as you push."
        - score: 2
        - description: The glossary maps push (v.) to 'fazer push'. Batch 8
          flagged 'Para enviar o branch atual...' as a push-sense 'enviar'
          outlier (then believed to be the only one); this batch reveals a second
          occurrence ('Se você planeja enviar um novo branch local...'). The same
          message already uses the glossary verb at the end ('ao fazer o push'),
          so the verb choice is inconsistent within one message. Suggest 'fazer
          push de'.
        - suggest-msgstr: "\\nSe você planeja basear seu trabalho em um branch
          upstream\\nque já existe no remoto, pode ser necessário
          executar\\n\\\"git fetch\\\" para recuperá-lo.\\n\\nSe você planeja
          fazer push de um novo branch local que\\nrastreará sua contraparte
          remota, você pode usar\\n\\\"git push -u\\\" para definir a
          configuração de upstream ao fazer o push."

    88. "add 'prunable' annotation to missing worktrees older than <ctime>"
        - score: 2
        - description: Gender agreement: the glossary assigns the feminine gender
          to 'worktree' ('a worktree'), and the file follows it elsewhere
          ('Enlistments do Scalar requerem uma worktree'). The plural adjective
          'mais antigos' is masculine; agreeing with the feminine 'worktrees'
          requires 'mais antigas'. Suggest 'a worktrees ausentes mais antigas que
          <ctime>'.
        - suggest-msgstr: "adicionar anotação 'prunable' a worktrees ausentes
          mais antigas que <ctime>"

    89. "allow adding an otherwise ignored submodule path"
        - score: 2
        - description: The adjacent sibling option description 'allow adding
          otherwise ignored files' is rendered idiomatically as 'permitir a
          adição de arquivos que seriam ignorados' ('files that would be
          ignored'). This entry literalizes 'otherwise' as 'de outra forma
          ignorado' ('ignored in another way'), which reads awkwardly and splits
          the same English concept into two different renderings. Suggest
          aligning with the sibling.
        - suggest-msgstr: "permitir a adição de um caminho de submódulo que seria
          ignorado"

    90. "also apply the patch (use with --stat/--summary/--check)"
        - score: 2
        - description: The parenthetical hint '(use with ...)' is an imperative
          suggestion addressed to the user, like the '(use ...)' hints that this
          file consistently renders with the imperative ('(use \"git add
          <file>...\" para incluir...)' , and batch 7 already flagged '(permitir
          com ...)' -> '(permita com ...)' for the same deviation). Here the
          infinitive 'usar' is used instead. Suggest '(use com ...)'.
        - suggest-msgstr: "também aplicar o patch (use com
          --stat/--summary/--check)"

    91. "any cloned submodules will be shallow"
        - score: 2
        - description: The glossary maps shallow to 'raso', and the file follows
          it in 14+ lines ('criar um clone raso', 'aprofundar o histórico do
          clone raso', 'não clonar repositório raso', 'a recomendação rasa').
          This entry alone renders it as 'superficiais'. Suggest 'rasos'.
        - suggest-msgstr: "quaisquer submódulos clonados serão rasos"

    92. "argument to --packfile must be a valid hash (got '%s')"
        - score: 2
        - description: Minor file-level split in the rendering of 'got' in error
          messages: the dominant form is the verb 'obteve' (~28 lines, e.g. "a
          branch is expected, got '%s'" → "um branch é esperado, obteve '%s'"),
          while the participle 'obtido' appears in ~10 lines including this one.
          Both forms are current in the file, so the team should standardize on
          one; this entry follows the minority form while the closest sibling
          expectation messages use 'obteve'.
        - suggest-msgstr: "o argumento para --packfile deve ser um hash válido
          (obteve '%s')"

    93. "assuming SHA-1; use --object-format to override"
        - score: 2
        - description: Verb split in the 'use X to override' hint sub-family: the
          six other hints render 'to override' as 'para sobrescrever' (four in
          this batch: 'cannot move a locked working tree' x2 and 'cannot remove a
          locked working tree' x2, all 'use 'move/remove -f -f' para
          sobrescrever'; plus the two worktree-prune hints ''%s' is a missing but
          already registered/locked worktree' elsewhere). This entry alone uses
          'para substituir'. (The option-description 'override <noun>' family
          legitimately uses 'substituir'; this entry belongs to the hint
          sub-family.) Batch-11 entry, reported here because the family evidence
          is completed by this batch's entries.
        - suggest-msgstr: "assumindo SHA-1; use --object-format para sobrescrever"

    94. "bad --ignore-submodules argument: %s"
        - score: 2
        - description: Structure split inside the sibling 'bad --<option>
          argument: %s' family: the siblings 'bad --color-moved argument: %s' and
          'bad --word-diff argument: %s' are rendered as 'argumento --color-moved
          inválido: %s' / 'argumento --word-diff inválido: %s' (option name plus
          postposed adjective), while this single entry uses the prepositional
          form 'argumento inválido para --ignore-submodules'. Suggest aligning
          with the sibling structure.
        - suggest-msgstr: "argumento --ignore-submodules inválido: %s"

    95. "bogus exit code %d for '%s' revision"
        - score: 2
        - description: Terminology split in the 'bogus' family: the other three
          occurrences are consistently rendered with 'falso/falsa' ('bogus config
          parameter' → 'parâmetro de configuração falso', 'bogus count in %s' →
          'contagem falsa em %s', 'bogus format in %s' → 'formato falso em %s'),
          while this entry alone uses 'inválido'. Suggest 'falso' for consistency.
        - suggest-msgstr: "código de saída %d falso para a revisão '%s'"

    96. "can't open patch '%s': %s"
        - score: 2
        - description: Tense split in the "can't" family: every other "can't ..."
          message in this batch is rendered with the present tense 'não é
          possível' ("can't add a note", "can't change the meaning", "can't
          connect", "can't create a branch", "can't dup", "can't fetch into",
          "can't load" x2, "can't read object"), and the file-wide convention
          maps can't → 'não é possível' and Could not → 'não foi possível'. This
          entry alone uses the past tense 'não foi possível'. Suggest the present
          tense.
        - suggest-msgstr: "não é possível abrir o patch '%s': %s"

    97. "can't revert as initial commit"
        - score: 2
        - description: Terminology issue: the file header glossary maps 'revert'
          to 'revert (fazer revert)' (kept in English, like 'fazer
          cherry-pick/commit/rebase/bisect'). This is the fourth outlier that
          renders 'revert' with the Portuguese verb 'reverter' (previously
          reported: 'Reverting is not possible' → 'reverter', 'revertendo' in the
          sequencer progress messages). Suggest the glossary form.
        - suggest-msgstr: "não é possível fazer revert como commit inicial"

    98. "cannot abort from a branch yet to be born"
        - score: 2
        - description: Terminology split in the 'unborn branch' family: 'unborn
          branch' is consistently rendered as 'branch não nascido' (6 lines:
          'create unborn branch', 'new unborn branch', 'Updating an unborn
          branch...', "cannot search for blob '%s' on an unborn branch", plus the
          worktree hints), and the sibling 'You are on a branch yet to be born'
          uses 'que ainda não nasceu'. This entry alone switches to 'ainda não
          criado' (not yet created). Suggest the 'nascido' family form.
        - suggest-msgstr: "não é possível abortar a partir de um branch ainda não
          nascido"

    99. "cannot drop root commit %s: it has no parent to replay onto"
        - score: 2
        - description: Two deviations in one entry. (1) The parenthetical
          '(drop)' is redundant: the family renders 'drop' plainly as 'descartar'
          ('cannot drop %s', 'cannot drop merge commit'). (2) 'root commit' is
          kept in English although the family consistently translates it as
          'commit raiz' (5 lines: 'Could not create new root commit', 'cannot
          fixup root commit', 'do not treat root commits as boundaries', 'found
          root commit %s with invalid data', 'writing fake root commit' - the
          fixup sibling being in this same batch).
        - suggest-msgstr: "não é possível descartar o commit raiz %s: não tem pai
          no qual ser reproduzido"

    100. "cannot force update the branch '%s' used by worktree at '%s'"
         - score: 2
         - description: Gender agreement: the glossary assigns the feminine
           gender to 'worktree' ('a worktree'), and the sibling messages in this
           very batch render the identical phrase as 'usado pela worktree em
           '%s'' ('cannot delete branch '%s' used by worktree at '%s'' and its
           bisect variant). This entry uses the masculine 'pelo worktree' (and
           the verb variant 'utilizado' instead of 'usado'). The same double
           deviation appears once more file-wide in ''%s' is already used by
           worktree at '%s''. Suggest the feminine form.
         - suggest-msgstr: "não é possível forçar a atualização do branch '%s'
           usado pela worktree em '%s'"

    101. "cannot fully parse %s=%s"
         - score: 2
         - description: Terminology split in the 'parse' family: the verb is
           consistently rendered as 'analisar' in ~50 entries ('cannot parse
           color/commit/parents', all 20+ 'could not parse' messages, 'failed to
           parse', 'unable to parse'). This entry alone keeps 'parse' as an
           English noun with 'fazer o parse completo'. Suggest the family verb.
         - suggest-msgstr: "não é possível analisar %s=%s completamente"

    102. "cannot have both --quiet and --verbose"
         - score: 2
         - description: One-off construction in the 'cannot' family: every other
           file entry opens with 'não é possível' (or the past-tense variant
           flagged separately), while this single message uses the impersonal
           'não pode haver' ('there cannot be'), which reads unnaturally for
           option incompatibility (options are not things that 'exist'). Suggest
           the family opening, e.g. 'não é possível usar ambos'.
         - suggest-msgstr: "não é possível usar ambos --quiet e --verbose"

    103. "cannot lock ref '%s': dangling symref already exists"
         - score: 2
         - description: Tense split in the 'cannot' family: file-wide,
           'cannot/Cannot' is rendered with the present tense 'não é possível' in
           ~219 entries, but 10 entries switch to the past tense 'não foi
           possível' (the reserved form for 'Could not'). Nine of them are in
           this batch: this entry plus the four sibling 'cannot lock ref'
           messages ('error reading reference', 'is at %s but expected %s',
           'reference is missing but expected %s', 'unable to resolve
           reference'), 'cannot chmod %cx', "cannot fstat gitattributes file
           '%s'", 'cannot parse commit %s', and 'cannot read blob %s for path %s'
           (the tenth, 'Cannot fetch both %s and %s to %s', sits in an earlier
           batch). The lock-ref sub-family is even split internally: the two
           remaining siblings 'expected symref with target' and 'reference
           already exists' use the present tense. Suggest the present tense.
         - suggest-msgstr: "não é possível bloquear o ref '%s': já existe um
           symref pendente"

    104. "cannot pread pack file"
         - score: 2
         - description: Verb split in the syscall family: 'cannot
           stat/fstat/lstat/opendir/readlink/chmod' are uniformly rendered as
           'executar <syscall>' (9 entries: "cannot stat '%s'", 'cannot stat
           template', 'cannot fstat bitmap file/packfile', "cannot lstat: '%s'",
           "cannot opendir '%s'", "cannot readlink '%s'", 'cannot chmod %cx').
           This entry alone uses 'fazer pread'. (The unlink entries, consistently
           translated as 'desvincular', form their own coherent sub-family and
           are not flagged.) Suggest 'executar pread'.
         - suggest-msgstr: "não é possível executar pread no arquivo de pack"

    105. "cannot revert during a cherry-pick."
         - score: 2
         - description: Terminology issue: the glossary maps 'revert' to 'revert
           (fazer revert)' (kept in English like 'fazer
           cherry-pick/commit/rebase/bisect'). The perfect sibling pair in this
           batch shows the contrast: 'cannot cherry-pick during a revert.' is
           rendered as 'não é possível fazer cherry-pick durante um revert.'
           (both terms as nouns), while this entry converts revert into the
           Portuguese verb 'reverter'. This is the fifth such outlier file-wide
           (previously reported: 'Reverting is not possible', 'revertendo',
           "can't revert as initial commit").
         - suggest-msgstr: "não é possível fazer revert durante um cherry-pick."

    106. "cannot select preferred pack %s with no objects"
         - score: 2
         - description: Cross-batch supplement (this message belongs to batch 13;
           reported here with the complete family evidence): the 'preferred pack'
           family has 7 messages, 6 of which translate it as 'pack preferido'
           ('could not determine MIDX preferred pack', 'could not determine
           preferred pack', 'could not find preferred pack for MIDX %s', 'failed
           to open preferred pack %s', "preferred pack '%s' is expired", 'unable
           to compute preferred pack', "unknown preferred pack: '%s'"). This is
           the single outlier using 'preferencial'.
         - suggest-msgstr: "não é possível selecionar o pack preferido %s sem
           objetos"

    107. "check reference database consistency"
         - score: 2
         - description: The same concept is rendered two ways inside the fsck
           messages: the sibling 'Checking ref database' is translated as
           'Verificando o banco de dados de refs' (ref kept in English per the
           glossary), while this entry uses 'banco de dados de referência'.
           Suggest 'banco de dados de refs' for consistency.
         - suggest-msgstr: "verificar a consistência do banco de dados de refs"

    108. "clear all previously-defined decoration filters"
         - score: 2
         - description: Hybrid term: 'decoration' is kept in English inside a
           Portuguese noun phrase ('filtros de decoration'), while the file
           translates the concept elsewhere ('decorate options' → 'opções de
           decoração', 'do not decorate refs that match <pattern>' → 'não decorar
           refs'). Suggest 'filtros de decoração'.
         - suggest-msgstr: "limpar todos os filtros de decoração previamente
           definidos"

    109. "clear fsmonitor valid bit"
         - score: 2
         - description: Structure: 'fsmonitor valid bit' denotes the bit that
           records fsmonitor validity (the FSMONITOR_VALID index flag); 'o bit de
           fsmonitor válido' misattaches the adjective and reads as 'the bit of
           valid fsmonitor'. The two siblings use bare apposition: 'clear
           assumed-unchanged bit' → 'limpar bit assumed-unchanged' and 'clear
           skip-worktree bit' → 'limpar bit skip-worktree' (also without the
           article). Suggest a clearer rendering of the validity-bit sense.
         - suggest-msgstr: "limpar o bit de validade do fsmonitor"

    110. "clone --recursive is not compatible with both --reference and
           --reference-if-able"
         - score: 2
         - description: The word 'both' carries the actual restriction semantics:
           in builtin/clone.c the error fires only when --reference AND
           --reference-if-able are given together (each option alone works fine
           with --recursive). Dropping 'both' makes the Portuguese read as if
           clone --recursive were incompatible with each option separately, which
           is a broader claim than the real behavior. Suggest adding 'juntos'.
         - suggest-msgstr: "clone --recursive não é compatível com --reference e
           --reference-if-able juntos"

    111. "close failed on standard output"
         - score: 2
         - description: Verb construction: all the close-failure siblings take a
           direct object ("failed to close pipe to '%s'" → 'falha ao fechar o
           pipe para', 'closing inotify file descriptor failed' → 'falha ao
           fechar o descritor de arquivo inotify', "failed to close '%s'" →
           'falha ao fechar '%s'', "failed to close rev-list's stdin" → 'falha ao
           fechar a stdin do rev-list'). This entry alone calques the English
           preposition as 'fechar NA saída padrão' ('close on the standard
           output'). Suggest the direct object.
         - suggest-msgstr: "falha ao fechar a saída padrão"

    112. "commit-graph has both zero and non-zero generations (e.g., commits '%s'
           and '%s')"
         - score: 2
         - description: The 'non-zero' family is rendered three different ways:
           'não zero' (this entry), the hyphenated 'não-zero' ('run_command
           returned non-zero status for %s' and its recursing sibling), and
           'diferente de zero' ('final chunk has non-zero id %<PRIx32>'). Suggest
           standardizing on the most idiomatic 'diferente de zero'.
         - suggest-msgstr: "o commit-graph tem gerações zero e diferentes de zero
           (ex., commits '%s' e '%s')"

    113. "commit-graph has incorrect OID order: %s then %s"
         - score: 2
         - description: Grammar: the sequence '%s depois %s' is missing a
           connector; Portuguese needs 'X e depois Y' or 'X, depois Y' to express
           'X then Y'. The bare juxtaposition '%s depois %s' is telegraphic and
           ungrammatical.
         - suggest-msgstr: "o commit-graph tem uma ordem de OID incorreta: %s e
           depois %s"

    114. "commit-graph oid fanout chunk is wrong size"
         - score: 2
         - description: Chunk names are split between English identifiers and
           translated phrases for the SAME chunks: the oid fanout chunk appears
           as 'chunk de fanout de oid' here but as 'chunk OID fanout' in
           'commit-graph required OID fanout chunk missing or corrupted';
           likewise the OID lookup chunk is 'chunk de pesquisa de OID' in
           'commit-graph OID lookup chunk is the wrong size' but 'chunk OID
           lookup' in 'commit-graph required OID lookup chunk missing or
           corrupted' (while 'base graphs' is always kept in English). Chunk
           names are format identifiers from the chunk-format spec; suggest
           keeping them intact.
         - suggest-msgstr: "o chunk OID fanout do commit-graph tem o tamanho
           errado"

    115. "control recursive pushing of submodules"
         - score: 2
         - description: The glossary maps push to 'push (fazer push)'. This is
           the third push-sense 'enviar/envio' outlier (batch 8: 'Para enviar o
           branch atual...', batch 10: 'Se você planeja enviar um novo branch
           local...'). The sibling options in this very batch keep the noun in
           English for the identical construction: 'control for recursive
           fetching of submodules' and 'control recursive fetching of submodules'
           → 'controlar o fetch recursivo de submódulos'. Suggest 'o push
           recursivo de submódulos'.
         - suggest-msgstr: "controlar o push recursivo de submódulos"

    116. "could not fetch %s from promisor remote"
         - score: 2
         - description: Inconsistent article usage inside the fetch-verb family:
           the glossary form is 'fazer fetch' and 20 messages follow it, while
           only 3 use 'fazer o fetch'. The sibling message in this very batch,
           'could not fetch %s' -> 'não foi possível fazer fetch de %s', shares
           the identical 'could not fetch' prefix and shows the expected form.
         - suggest-msgstr: "não foi possível fazer fetch de %s do remoto promisor"

    117. "could not generate todo list"
         - score: 2
         - description: Redundant parenthesized annotation: the msgstr glosses
           the todo list as 'lista de tarefas (todo)'. The todo-list family (10
           messages) normally uses plain 'lista de tarefas' with no annotation,
           e.g. the sibling 'edit the todo list during an interactive rebase' ->
           'editar a lista de tarefas'. Only 2 entries in the file carry such an
           annotation (this one and 'You are editing the todo file' -> 'arquivo
           de tarefas (todo file)').
         - suggest-msgstr: "não foi possível gerar a lista de tarefas"

    118. "could not parse commit from NOTES_MERGE_PARTIAL."
         - score: 2
         - description: The verb 'parse' is consistently translated as 'analisar'
           (~50 occurrences across the file). This entry uses the hybrid 'fazer o
           parse'. In this batch alone, 22 of the 24 'could not parse' messages
           use 'analisar'; the two outliers are this message and the '`log`
           output' one. Including the previously reported 'cannot fully parse
           %s=%s' (batch 12, whose report said 'this entry alone'), the count of
           'fazer o parse' is actually 3.
         - suggest-msgstr: "não foi possível analisar o commit de
           NOTES_MERGE_PARTIAL."

    119. "could not parse first line of `log` output: did not start with 'commit
           ': '%s'"
         - score: 2
         - description: Same 'parse' -> 'analisar' inconsistency as the previous
           entry: this is one of only 3 'fazer o parse' occurrences in the whole
           file (~50 sibling messages use 'analisar', including 22 of 24 'could
           not parse' messages in this batch).
         - suggest-msgstr: "não foi possível analisar a primeira linha da saída
           do `log`: não começava com 'commit ': '%s'"

    120. "could not push to %s"
         - score: 2
         - description: The glossary maps 'push' to the English term ('fazer
           push'). Translating the verb as 'enviar' is a recurring outlier: this
           is the 4th reported occurrence (earlier batches reported 'has no
           upstream branch' -> 'Para enviar o branch atual', 'planning on basing'
           -> 'enviar', and 'control recursive pushing' -> 'envio recursivo').
           Sibling transport messages keep the English term (e.g. "You are
           pushing to remote" -> 'fazendo push').
         - suggest-msgstr: "não foi possível fazer push para %s"

    121. "could not revert %s... %s"
         - score: 2
         - description: The glossary (po/pt_BR.po header) maps 'revert' to the
           English term kept as a noun with the verb phrase 'fazer revert'. This
           entry translates it as the Portuguese verb 'reverter', continuing a
           documented outlier sequence: earlier batches already reported 4
           occurrences of 'reverter' ('Reverting is not possible', 'revertendo',
           "can't revert as initial commit", 'cannot revert during a
           cherry-pick'). This sequencer-family message is the direct sibling of
           "could not apply %s... %s" (same ellipsis format, translated
           'aplicar'), showing the same code path treats the action verb
           consistently while this entry diverges from the glossary.
         - suggest-msgstr: "não foi possível fazer revert de %s... %s"

    122. "could not stat '%s'"
         - score: 2
         - description: Inconsistent rendering of the stat syscall: 10 sibling
           messages translate stat as 'executar stat' (e.g. 'could not stat %s'
           -> 'executar stat em %s', 'could not stat file' -> 'executar stat no
           arquivo', 'failed to stat' -> 'falha ao executar stat'), while this
           entry alone paraphrases it as 'obter o status de'. The syscall family
           convention is to keep the syscall name and use 'executar'.
         - suggest-msgstr: "não foi possível executar stat em '%s'"

    123. "could not write index"
         - score: 2
         - description: Verb split in the write family: 22 messages starting with
           'could not write' or 'cannot write' use 'gravar', while only 3 use
           'escrever' ('could not write index', 'cannot write bundle version %d
           with algorithm %s', 'cannot write split index for a sparse index').
           The same batch already uses 'gravar' for ~20 other 'could not write'
           strings, so this entry is the outlier.
         - suggest-msgstr: "não foi possível gravar o índice"

    124. "couldn't find remote ref %s"
         - score: 2
         - description: Terminology inconsistency: the glossary keeps 'ref' in
           English, and 143 messages with 'ref'/'refs' in the source keep the
           English term. Only 17 messages translate it as
           'referência'/'referências'. In this very batch the sibling 'couldn't
           find remote ref HEAD' correctly keeps 'ref remota'.
         - suggest-msgstr: "não foi possível encontrar a ref remota %s"

    125. "create reflog for new branch"
         - score: 2
         - description: Gender inconsistency: the glossary treats 'branch' as
           masculine ('um novo branch'), and 14 occurrences in the file use 'novo
           branch'. This is the single occurrence using the feminine form 'nova
           branch'.
         - suggest-msgstr: "criar reflog para novo branch"

    126. "delete refs"
         - score: 2
         - description: Same ref-terminology inconsistency: the source uses the
           short form 'refs', which the vast majority of the file keeps as
           'refs'. Sibling messages in this batch keep it ('delete replace refs'
           -> 'excluir refs de substituição', 'delete symbolic ref' -> 'excluir
           ref simbólica'). This entry translates it as 'referências'.
         - suggest-msgstr: "excluir refs"

    127. "deprecated: use --empty=keep instead"
         - score: 2
         - description: The standalone adverb 'instead' is translated 'em vez
           disso' in 22 messages across the file (e.g. 'do not fetch a packfile;
           instead, print ancestors...' -> 'em vez disso, imprimir...'). Only 2
           messages use the calque 'no lugar' (this one and 'Using '%s' as the
           name for the initial branch...'). Suggest standardizing on 'em vez
           disso'.
         - suggest-msgstr: "obsoleto: use --empty=keep em vez disso"

    128. "edit files in place"
         - score: 2
         - description: Redundant parenthesized gloss: 'edit files in place' is
           translated as 'editar arquivos no local', which already conveys the
           meaning. The appended '(in-place)' is unnecessary and this is the only
           occurrence of the phrase in the file.
         - suggest-msgstr: "editar arquivos no local"

    129. "error while closing pack file"
         - score: 2
         - description: Terminology inconsistency: the pack-file/packfile concept
           is kept as 'packfile' or 'arquivo de pack' in almost every other
           message (e.g. 'cannot pread pack file' -> 'arquivo de pack', 'do not
           fetch a packfile' -> 'packfile', 'failed to add packfile' ->
           'packfile'). This is the only message that renders it as the generic
           Portuguese 'arquivo do pacote', losing the 'pack' technical term
           entirely.
         - suggest-msgstr: "erro ao fechar o arquivo de pack"

    130. "expected flush after fetch arguments"
         - score: 2
         - description: Word-order inconsistency in the 'expected flush' family:
           three sibling messages use 'flush esperado' ('expected flush after
           bundle-uri listing', 'expected flush after capabilities', 'expected
           flush after ref listing'), while this entry and the next one place the
           noun after the participle ('esperado flush').
         - suggest-msgstr: "flush esperado após os argumentos do fetch"

    131. "expected flush after ls-refs arguments"
         - score: 2
         - description: Same word-order inconsistency as the previous entry: the
           majority form in this batch is 'flush esperado', but this entry uses
           'esperado flush'.
         - suggest-msgstr: "flush esperado após os argumentos de ls-refs"

    132. "failed to push some refs to '%s'"
         - score: 2
         - description: Double terminology slip. (1) The glossary maps 'push' to
           the English term ('fazer push'); this is the 6th reported occurrence
           of the verb rendered as 'enviar'/'envio' (earlier batches: --atomic
           pushing, 'no upstream branch', 'planning on basing', 'control
           recursive pushing', 'could not push to %s'). The sibling in this very
           batch, 'failed to push all needed submodules', correctly keeps 'fazer
           push'. (2) The source uses the short form 'refs', which the file
           normally keeps in English (only ~17 of ~160 ref-containing messages
           translate it as 'referência'); here it is translated as 'referências'.
         - suggest-msgstr: "falha ao fazer push de algumas refs para '%s'"

    133. "failed to write correct number of base graph ids"
         - score: 2
         - description: Verb split in the write family: across 'could not write',
           'cannot write', 'failed to write' and 'error writing' messages the
           file uses 'gravar' 33 times and 'escrever' only 6 times. This batch
           contributes two of the 'escrever' outliers (the other is 'failed to
           write multi-pack-index'); all other 'failed to write' strings in the
           batch use 'gravar'.
         - suggest-msgstr: "falha ao gravar o número correto de IDs de base graph"

    134. "failed to write multi-pack-index"
         - score: 2
         - description: Same 'gravar'/'escrever' inconsistency as the previous
           entry: this is one of only 6 occurrences of 'escrever' in the
           write-verb family, while 33 sibling messages use 'gravar'.
         - suggest-msgstr: "falha ao gravar o multi-pack-index"

    135. "failed utime() on %s"
         - score: 2
         - description: Inconsistent rendering of syscalls: the file consistently
           uses 'executar <syscall>' for stat/lstat/fstat (e.g. 'cannot fstat
           packfile' -> 'executar fstat', 'failed to lstat' -> 'executar lstat',
           'unable to fstat' -> 'executar fstat'). The two utime messages alone
           use the ungrammatical calque 'falha em utime() em'. The matching entry
           with the quoted path is the next issue.
         - suggest-msgstr: "falha ao executar utime() em %s"

    136. "failed utime() on '%s'"
         - score: 2
         - description: Same utime syscall inconsistency as the previous entry.
         - suggest-msgstr: "falha ao executar utime() em '%s'"

    137. "fetching ref %s failed: %s"
         - score: 2
         - description: Same fetch-verb inconsistency as the previous entry: this
           message translates fetching as 'buscar', while the sibling 'fetching a
           group and specifying refspecs does not make sense' in this very batch
           uses 'fazer fetch de um grupo'. The ref terminology is correctly kept
           as 'ref'.
         - suggest-msgstr: "falha ao fazer fetch da ref %s: %s"

    138. "fixup makes commit %s empty"
         - score: 2
         - description: Parenthesized gloss inconsistency: in the rebase command
           help the technical term 'fixup' is kept in English ('f, fixup [-C |
           -c] <commit> = ...'), and in other error messages it is also kept as a
           noun ('cannot fixup root commit' -> 'fazer fixup do commit raiz').
           These two messages translate it as 'correção (fixup)', adding a
           redundant parenthetical gloss. The matching entry 'fixup would produce
           conflicts; aborting' has the same pattern.
         - suggest-msgstr: "o fixup torna o commit %s vazio"

    139. "fixup would produce conflicts; aborting"
         - score: 2
         - description: Same 'fixup' parenthetical-gloss inconsistency as the
           previous entry.
         - suggest-msgstr: "o fixup produziria conflitos; abortando"

    140. "force overwrite of local branch"
         - score: 2
         - description: Inconsistent translation of 'overwrite' inside this
           batch: the two siblings 'force overwrite of existing files' and 'force
           overwrite of local reference' use the established technical noun
           'sobrescrita', while this entry uses the generic 'substituição'. The
           rest of the file also prefers 'sobrescrever' for the verb form.
         - suggest-msgstr: "forçar a sobrescrita do branch local"

    141. "fstat on %s failed"
         - score: 2
         - description: Inconsistent rendering of the fstat syscall: all other
           fstat messages keep the syscall name and use 'executar fstat' (e.g.
           'cannot fstat packfile' -> 'não é possível executar fstat no
           packfile', 'failed to lstat' -> 'falha ao executar lstat'). This entry
           alone drops the verb and uses the telegraphic 'fstat em %s falhou'.
         - suggest-msgstr: "falha ao executar fstat em %s"

    142. "generate parts of a cover letter based on a branch's description"
         - score: 2
         - description: Gender-agreement error: the participle 'baseado' agrees
           with the masculine singular, but it refers back to 'partes' (feminine
           plural). It should be 'baseadas na descrição'.
         - suggest-msgstr: "gerar partes de uma carta de apresentação baseadas na
           descrição de um branch"

    143. "git fetch-pack: expected ACK/NAK, got '%s'"
         - score: 2
         - description: Inconsistent rendering of the 'expected ... got' /
           'expected ...' pattern inside the git fetch-pack error family. The
           five related messages use three different constructions: (1) fronted
           participles 'esperado ..., obtido ...'; (2) impersonal past
           'esperava-se ..., obteve ...'; and (3) postposed participle '...
           esperado/a'. For a uniform user experience the family should share a
           single syntactic pattern, e.g. the impersonal past consistently.
         - suggest-msgstr: "git fetch-pack: esperava-se ACK/NAK, obteve '%s'"

    144. "gpg.ssh.defaultKeyCommand failed: %s %s"
         - score: 2
         - description: Verb construction inconsistent with the failed/error
           family. Across the file failure messages overwhelmingly use 'falha ao'
           (228 occurrences) or 'falhou ao', while 'falha em' is rare and used
           mainly for generic '%s failed' or syscall calques. This specific
           command-failure message should follow the dominant pattern, e.g.
           'falha ao executar gpg.ssh.defaultKeyCommand'.
         - suggest-msgstr: "falha ao executar gpg.ssh.defaultKeyCommand: %s %s"

    145. "how to handle commits that become empty"
         - score: 2
         - description: Inconsistent translation of 'handle' in the 'how to
           handle' option-description family. Two entries use 'tratar' ('commits
           that become empty', 'signed commits', 'signed tags') while two
           siblings use 'lidar' ('descendants that become empty', 'empty
           patches'). The family should pick one verb for uniform help text.
         - suggest-msgstr: "como lidar com commits que se tornam vazios"

    146. "ignoring %s because the protocol does not support it"
         - score: 2
         - description: Pronoun/object rendering differs between the two nearly
           identical 'protocol does not support it' messages: this entry uses the
           demonstrative 'isso', while the sibling with a trailing period
           ('...support it.') uses the direct object pronoun 'o' referring back
           to '%s'. Both are grammatically acceptable, but the pair should be
           harmonized.
         - suggest-msgstr: "ignorando %s porque o protocolo não o suporta"

    147. "inotify_add_watch('%s') failed"
         - score: 2
         - description: Inconsistent rendering of the inotify syscalls: the file
           uses 'executar <syscall>' for stat/lstat/fstat/read/write/utime
           failures (e.g. 'falha ao executar fstat', 'falha ao executar utime'),
           while the three inotify messages alone use the telegraphic
           '<syscall>() falhou'. All three entries should follow the same 'falha
           ao executar <syscall>' convention.
         - suggest-msgstr: "falha ao executar inotify_add_watch('%s')"

    148. "invalid marker-size '%s', expecting an integer"
         - score: 2
         - description: Inconsistent translation of 'expecting an integer' in the
           invalid-config-value family. The sibling 'invalid max-connections'
           uses 'esperando um inteiro', while this entry inserts 'número'
           ('esperando um número inteiro'). The pair should be harmonized.
         - suggest-msgstr: "marker-size inválido '%s', esperando um inteiro"

    149. "limit to cheap rename/copy detection if the number of rename/copy
           targets exceeds this value"
         - score: 2
         - description: Mood inconsistency in the 'limit ...' option-description
           family: seven related entries use the infinitive 'limitar' (e.g.
           'limitar a janela do pack', 'limitar a branches'), while three entries
           use the indicative third-person singular 'limita' (this one, 'limits
           processing to reflogs...', 'limits the maximum delta depth', 'limits
           the maximum number of threads'). Help text should use a uniform verb
           form.
         - suggest-msgstr: "limitar à detecção barata de renomeação/cópia se o
           número de destinos de renomeação/cópia exceder este valor"

    150. "lstat('%s') failed"
         - score: 2
         - description: Inconsistent rendering of the lstat syscall: all other
           lstat messages use 'executar lstat' ('cannot lstat' -> 'não é possível
           executar lstat em', 'could not lstat' -> 'não foi possível executar
           lstat em', 'failed to lstat' -> 'falha ao executar lstat em'). This
           entry alone drops the verb and uses the telegraphic 'lstat(...)
           falhou'.
         - suggest-msgstr: "falha ao executar lstat em '%s'"

    151. "make first mail a reply to <message-id>"
         - score: 2
         - description: Inconsistent translation of 'make' in option
           descriptions. Two related entries use 'fazer' ('make committer date
           match...', 'make replay advance...'), while the other four use
           'tornar' (this entry, 'make index objects head nodes', 'make reflogs
           head nodes', 'make the output relative...'). The family should choose
           one verb for uniform help text; 'fazer' is the more natural choice for
           causative 'make'.
         - suggest-msgstr: "fazer o primeiro e-mail ser uma resposta a
           <message-id>"

    152. "merge failed while applying fixup"
         - score: 2
         - description: Parenthesized gloss redundancy for the technical term
           'fixup': in the rebase command help and other error messages the term
           is kept in English ('f, fixup [-C | -c] <commit>', 'cannot fixup root
           commit' -> 'não é possível fazer fixup do commit raiz'). This message
           adds a Portuguese gloss plus the English term in parentheses, which is
           inconsistent with the established handling of 'fixup'.
         - suggest-msgstr: "falha no merge ao aplicar o fixup"

    153. "merge: Unable to write new index file"
         - score: 2
         - description: Verb split in the write family: across 'could not write',
           'cannot write', 'failed to write' and 'Unable to write' messages the
           file uses 'gravar' as the dominant verb. This entry uses 'escrever',
           matching only a handful of outliers in the family.
         - suggest-msgstr: "merge: não foi possível gravar o novo arquivo de
           índice"

    154. "migrated refs can be found at '%s'"
         - score: 2
         - description: Gender-agreement error: the participle 'migrados' is
           masculine plural, but it refers back to 'refs' which is feminine
           plural in Portuguese. It should be 'refs migradas'.
         - suggest-msgstr: "refs migradas podem ser encontradas em '%s'"

    155. "mirror all refs"
         - score: 2
         - description: Terminology drift for 'refs': the glossary keeps 'ref /
           refspec' in English, and the vast majority of ref-related messages
           keep 'ref'/'refs' untranslated. This entry translates it as
           'referências', contradicting the established convention.
         - suggest-msgstr: "espelhar todas as refs"

    156. "missing opt-spec before option flags"
         - score: 2
         - description: Redundant parenthetical gloss: the original msgid only
           says 'option flags', but the translation expands it to 'sinalizadores
           (flags)'. The English technical term 'flags' is already widely used in
           the file without a gloss (e.g. 'missing opt-spec before option flags'
           is the only place where this concept appears). The parenthetical adds
           noise.
         - suggest-msgstr: "opt-spec faltando antes dos flags de opção"

    157. "mmap failed%s"
         - score: 2
         - description: Inconsistent rendering of the mmap syscall: the file uses
           'executar <syscall>' for stat/lstat/fstat/read/write/utime/inotify
           failures. This entry uses the telegraphic 'falha no mmap' instead of
           'falha ao executar mmap'.
         - suggest-msgstr: "falha ao executar mmap%s"

    158. "multiple branches detected, incompatible with --set-upstream"
         - score: 2
         - description: Number-agreement error: the sentence subject is the
           plural 'múltiplos branches detectados', so the following predicate
           adjective should be plural 'incompatíveis', not singular
           'incompatível'.
         - suggest-msgstr: "múltiplos branches detectados, incompatíveis com
           --set-upstream"

    159. "no input file given for in-place editing"
         - score: 2
         - description: Redundant parenthetical gloss for 'in-place': the file
           handles the adverb consistently elsewhere (e.g. 'edit files in place'
           was already translated with a redundant '(in-place)' gloss). This
           entry repeats the same pattern, adding an English term in parentheses
           after a Portuguese paraphrase. The glossary does not require a gloss
           for this concept.
         - suggest-msgstr: "nenhum arquivo de entrada fornecido para edição
           in-place"

    160. "no such ref: %.*s"
         - score: 2
         - description: Terminology and pattern inconsistency in the 'no such
           ...' error family. All siblings use the 'não há <term>' pattern and
           keep Git technical terms in English ('no such branch' -> 'não há
           branch', 'no such remote ref' -> 'não há ref remota', 'no such
           section' -> 'não há seção'). This entry alone translates 'ref' as
           'referência' and switches to 'referência inexistente', contradicting
           the glossary rule that 'ref / refspec' stays in English.
         - suggest-msgstr: "não há ref: %.*s"

    161. "non-directories cannot have subtrees"
         - score: 2
         - description: Spelling/hyphenation inconsistency: other messages use
           'subtrees' without a hyphen, while this entry uses 'sub-trees'.
         - suggest-msgstr: "não-diretórios não podem ter subtrees"

    162. "not sending a push certificate since the receiving end does not support
           --signed push"
         - score: 2
         - description: Literal command-line option order is changed: the
           original '--signed push' becomes 'push --signed'. Per the glossary,
           command-line options and literal values should not be reordered.
         - suggest-msgstr: "nenhum certificado de push será enviado porque o lado
           receptor não suporta --signed push"

    163. "object %s not found"
         - score: 2
         - description: Missing definite article compared with the rest of the
           'object %s' error family. Sibling messages consistently use 'o objeto
           %s ...' (e.g., 'o objeto %s já tem uma marca', 'o objeto %s está
           corrompido'). This entry drops the article and reads less natural.
         - suggest-msgstr: "o objeto %s não encontrado"

    164. "pack-objects did not write a '%s' file for pack %s-%s"
         - score: 2
         - description: The English verb 'write' is translated inconsistently
           across the file: some messages use 'escrever' (e.g., 'não foi possível
           escrever o novo arquivo de índice') and others use 'gravar' (e.g.,
           'Não foi possível gravar o novo arquivo de índice'). This entry uses
           'gravar', contributing to the split. Picking one verb for the write
           family would improve consistency.
         - suggest-msgstr: "pack-objects não escreveu um arquivo '%s' para o pack
           %s-%s"

    165. "packet write failed - data exceeds max packet size"
         - score: 2
         - description: Article inconsistency within the 'packet write failed'
           family: one sibling says 'falha ao escrever o pacote: %s' and another
           says 'falha ao escrever pacote com formato'. This entry omits the
           definite article, creating a jagged set of error messages.
         - suggest-msgstr: "falha ao escrever o pacote - os dados excedem o
           tamanho máximo do pacote"

    166. "pass it through git-mailinfo"
         - score: 2
         - description: Inconsistent verb choice for 'pass it through': the
           sibling entry 'pass it through git-apply' is translated as 'passar
           pelo git-apply', while this entry uses 'processar com git-mailinfo'.
           The two messages should use the same phrasing for the same concept.
         - suggest-msgstr: "passar pelo git-mailinfo"

    167. "print only branches that are merged"
         - score: 2
         - description: Verb inconsistency for the English verb 'print'. The file
           alternates between 'imprimir' and 'exibir' for the same 'print only
           ...' option family (e.g., 'imprimir apenas refs que foram mescladas'
           vs 'exibir apenas branches que foram mesclados'). A single Portuguese
           verb should be chosen for consistency.
         - suggest-msgstr: "imprimir apenas branches que foram mesclados"

    168. "print only tags that are merged"
         - score: 2
         - description: Inconsistent rendering of the passive 'merged' across the
           'print only ... that are merged' family. Branches and refs use 'foram
           mesclados/mescladas', while tags use the periphrasis 'sofreram merge'.
           The same construction should be used for all three noun types.
         - suggest-msgstr: "imprimir apenas tags que foram mescladas"

    169. "prune remote-tracking branches no longer on remote"
         - score: 2
         - description: Verb inconsistency in the 'prune' option family. The file
           consistently uses 'podar' for pruning (e.g., 'podar refs soltas',
           'podar entradas mais antigas'), but this entry switches to 'remover'.
           The original command concept is 'prune', so 'podar' should be used for
           uniformity.
         - suggest-msgstr: "podar branches de rastreamento remoto que não existem
           mais no remoto"

    170. "read a pattern list over stdin"
         - score: 2
         - description: Terminology inconsistency for 'stdin' within the 'read
           ... from stdin' family. Sibling entries translate it as 'entrada
           padrão' (e.g., 'ler comandos da entrada padrão'), while this entry and
           several others keep the English abbreviation 'stdin'. Pick one form
           for consistency.
         - suggest-msgstr: "ler uma lista de padrões através da entrada padrão"

    171. "refusing to %s notes in %s (outside of refs/notes/)"
         - score: 2
         - description: Grammar and fidelity issue: the original structure is
           'refusing to <command> notes in <location>', but the translation
           rewrites it as 'recusando-se a fazer %s em notas em %s' ('refusing to
           do %s on notes in %s'). This forces an extra 'fazer' and 'em' and
           produces awkward output such as 'recusando-se a fazer add em notas em
           ...' instead of a more direct translation.
         - suggest-msgstr: "recusando-se a %s notas em %s (fora de refs/notes/)"

    172. "remote did not send all necessary objects"
         - score: 2
         - description: Missing definite article compared with the rest of the
           'remote ...' message family. Sibling messages consistently use 'o
           remoto ...' (e.g., 'o remoto não suporta object-info', 'o servidor
           remoto enviou ...'). This entry drops the article and reads less
           natural.
         - suggest-msgstr: "o remoto não enviou todos os objetos necessários"

    173. "remote transport reported error"
         - score: 2
         - description: Awkward word order: the literal translation of the noun
           phrase 'remote transport reported error' becomes 'erro relatado de
           transporte remoto', which is hard to parse. A more natural rendering
           would use a subject-verb structure ('o transporte remoto relatou um
           erro') or place the modifier before the noun ('erro relatado pelo
           transporte remoto').
         - suggest-msgstr: "o transporte remoto relatou um erro"

    174. "repository '%s' not found"
         - score: 2
         - description: Missing definite article compared with the rest of the
           'repository %s ...' family. Sibling messages consistently use 'o
           repositório ...' (e.g., 'o repositório '%s' não existe', 'o
           repositório em '%s' tem um problema de formato').
         - suggest-msgstr: "o repositório '%s' não encontrado"

    175. "root %s"
         - score: 2
         - description: Terminology inconsistency: the standalone Git term 'root'
           is kept in English elsewhere in the file ('root' -> 'root'), but this
           entry translates it as 'raiz'. The glossary keeps Git technical terms
           in English when they are command/option/concepts the user sees.
         - suggest-msgstr: "root %s"

    176. "scan pack-indexes listed by stdin for commits"
         - score: 2
         - description: Awkward double use of 'por' ('listados por stdin por
           commits') makes the option description hard to read. The second 'por'
           should be replaced by a clearer preposition or phrase such as 'à
           procura de commits'.
         - suggest-msgstr: "escanear os pack-indexes listados por stdin à procura
           de commits"

    177. "send-pack: unable to fork off fetch subprocess"
         - score: 2
         - description: Inconsistent handling of 'fork off' within the same error
           family. The sibling message 'promisor-remote: unable to fork off fetch
           subprocess' is translated as 'não foi possível fazer o fork do
           subprocesso de fetch', keeping the technical term 'fork'. This entry
           paraphrases it as 'iniciar', which loses the specific syscall meaning.
         - suggest-msgstr: "send-pack: não foi possível fazer o fork do
           subprocesso de fetch"

    178. "server doesn't support feature '%s'"
         - score: 2
         - description: Missing definite article compared with the rest of the
           'server ...' message family. Sibling messages consistently use 'o
           servidor ...' (e.g., 'o servidor não suporta wait-for-done', 'o
           servidor não suporta '%s'').
         - suggest-msgstr: "o servidor não suporta a funcionalidade '%s'"

    179. "set the IMAP host with 'git config imap.host <host>'.\\n(e.g., 'git
           config imap.host imaps://imap.example.com')"
         - score: 2
         - description: Mood inconsistency in option descriptions. The file uses
           the infinitive for option descriptions (e.g., 'definir configuração
           dentro do novo repositório', 'definir o nível de compressão'), but
           this entry and 'set the target folder...' use the imperative 'defina'.
           This makes the option help read like a command rather than a
           description.
         - suggest-msgstr: "definir o host IMAP com 'git config imap.host
           <host>'.\\n(ex., 'git config imap.host imaps://imap.example.com')"

    180. "show trees when recursing"
         - score: 2
         - description: Awkward wording: 'ao ser recursivo' is a literal and
           ungrammatical rendering of 'when recursing'. A more natural phrasing
           would be 'ao usar recursão' or 'ao recursar', matching the style used
           in other recursive options (e.g., 'mostrar entradas de tree ao usar
           recursão em subtrees').
         - suggest-msgstr: "mostrar trees ao usar recursão"

    181. "specify if tags should be fetched during clone"
         - score: 2
         - description: Verb-family inconsistency: the glossary and the rest of
           the file render the fetch action as 'fazer fetch', but this entry uses
           the passive periphrasis 'obtidas por fetch', breaking the established
           verb family.
         - suggest-msgstr: "especificar se deve ser feito fetch das tags durante
           o clone"

    182. "tag '%s' not found."
         - score: 2
         - description: Article inconsistency: the majority of 'tag' error
           messages in this file use the definite article ('a tag'), but this
           message omits it.
         - suggest-msgstr: "a tag '%s' não encontrada."

    183. "tag on stdin did not pass our strict fsck check"
         - score: 2
         - description: Terminology inconsistency: most stdin-related messages
           keep the technical term 'stdin', while this entry translates it as
           'entrada padrão'.
         - suggest-msgstr: "a tag no stdin não passou na nossa verificação
           rigorosa do fsck"

    184. "tag on stdin did not refer to a valid object"
         - score: 2
         - description: Terminology inconsistency: most stdin-related messages
           keep the technical term 'stdin', while this entry translates it as
           'entrada padrão'.
         - suggest-msgstr: "a tag no stdin não se referia a um objeto válido"

    185. "templates not found in %s"
         - score: 2
         - description: Terminology inconsistency: 'template' is translated as
           'modelo' elsewhere in the file (e.g., 'diretório de modelo', 'modelo
           de commit'), but this entry keeps the English word.
         - suggest-msgstr: "modelos não encontrados em %s"

    186. "the number of objects to write"
         - score: 2
         - description: Verb-family inconsistency: 'write' in Git object/index
           contexts is rendered as 'gravar' in most of the file and even in the
           related entry 'there were errors while writing' in this same batch,
           but here it uses 'escrever'.
         - suggest-msgstr: "o número de objetos para gravar"

    187. "the remote end hung up unexpectedly"
         - score: 2
         - description: Phrase inconsistency: the parallel message 'the remote
           end hung up upon initial contact' in this batch uses 'o remoto
           encerrou a conexão', and the file otherwise prefers 'lado remoto' for
           'remote end'. The literal 'extremidade remota' wording is awkward and
           inconsistent.
         - suggest-msgstr: "o lado remoto encerrou a conexão inesperadamente"

    188. "trying to write non-commit object %s to branch '%s'"
         - score: 2
         - description: Verb-family inconsistency: in this same batch 'too many
           commits to write graph' uses 'gravar' for 'write', and Git
           object/index write contexts throughout the file predominantly use
           'gravar'. This entry and the related 'trying to write ref/reflog'
           entries use 'escrever' instead.
         - suggest-msgstr: "tentando gravar o objeto não-commit %s no branch '%s'"

    189. "unable to delete '%s': remote ref does not exist"
         - score: 2
         - description: Terminology inconsistency: the glossary keeps 'ref /
           refspec' in English, and sibling entries such as 'trying to write ref
           %s' keep 'ref'. This entry translates 'remote ref' as 'referência
           remota', deviating from the established convention.
         - suggest-msgstr: "não foi possível excluir '%s': o ref remoto não
           existe"

    190. "unable to get credential storage lock in %d ms"
         - score: 2
         - description: Terminology inconsistency: the file keeps the Git
           technical term 'lock' in English in almost every context (e.g., 'lock
           do índice', 'lock file', '--lock'). This entry translates it as
           'bloqueio', breaking the established terminology family.
         - suggest-msgstr: "não foi possível obter o lock do armazenamento de
           credenciais em %d ms"

    191. "unable to write request to remote"
         - score: 2
         - description: Terminology inconsistency: the noun 'request' is
           translated as 'requisição' here and in the 'cannot deflate request'
           messages, but as 'solicitação' in other user-facing messages such as
           'Server does not allow request for unadvertised object' and 'no info
           viewer handled the request'. One term should be chosen for consistency.
         - suggest-msgstr: "não foi possível gravar a solicitação no remoto"

    192. "unknown ref storage format '%s'"
         - score: 2
         - description: Terminology inconsistency: the glossary keeps 'ref /
           refspec' in English, and other compounds such as 'invalid ref format'
           use 'formato de ref'. This entry translates the compound 'ref storage'
           as 'armazenamento de referência', deviating from the established
           convention.
         - suggest-msgstr: "formato de armazenamento de ref desconhecido '%s'"

    193. "unknown ref storage format: '%s'"
         - score: 2
         - description: Terminology inconsistency: the glossary keeps 'ref /
           refspec' in English, and other compounds such as 'invalid ref format'
           use 'formato de ref'. This entry translates the compound 'ref storage'
           as 'armazenamento de referência', deviating from the established
           convention.
         - suggest-msgstr: "formato de armazenamento de ref desconhecido: '%s'"

    194. "unset all multi-valued config options"
         - score: 2
         - description: Terminology inconsistency: the verb 'unset' is translated
           as 'desdefinir' in error messages such as 'could not unset' and
           'failed to unset', but the option descriptions in this batch use
           'remover'. One verb should be chosen for the 'unset' family.
         - suggest-msgstr: "desdefinir todas as opções de configuração com
           múltiplos valores"

    195. "use <n> ipc worker threads"
         - score: 2
         - description: Terminology inconsistency: in this same batch 'use <n>
           worker threads' is translated as 'threads de trabalho', but this entry
           keeps 'worker' in English and places 'ipc' after it, producing the
           awkward 'threads de worker ipc'. The two 'worker thread' messages
           should use the same Portuguese wording.
         - suggest-msgstr: "usar <n> threads de trabalho ipc"

    196. "write a new incremental MIDX"
         - score: 2
         - description: Inconsistent translation of the infinitive verb 'write'
           in option descriptions. Most similar entries in this batch use
           'escrever' (e.g., 'escrever um índice de bitmap', 'escrever o
           índice'), but several object/index-writing options use 'gravar'
           (including 'write a new incremental MIDX', 'write fetched references',
           'write multi-pack bitmap', 'write multi-pack index', 'write stream
           object', 'write the multi-pack-index chain file', and 'write the
           object into the object database'). Brazilian Portuguese readers
           understand both verbs, but mixing them within the same command-help
           context hurts consistency. Suggest picking one verb for infinitive
           'write' options and applying it throughout; 'escrever' is already the
           majority choice in this batch.
         - suggest-msgstr: "escrever um novo MIDX incremental"

    197. "write_reuse_object: unable to parse object header of %s"
         - score: 2
         - description: The verb 'parse' is consistently translated as 'analisar'
           throughout the file (e.g., 'não foi possível analisar o commit', 'não
           é possível analisar o objeto'). Using the English borrowing 'fazer o
           parse' here is inconsistent and unnecessary when an established
           Portuguese equivalent exists. Suggest using 'analisar' to align with
           the file-wide terminology.
         - suggest-msgstr: "write_reuse_object: não foi possível analisar o
           cabeçalho do objeto de %s"

    198. "writing to stdin is not supported"
         - score: 2
         - description: The source term 'stdin' is preserved untranslated in most
           of this file (e.g., '--stdin só pode ser usado...', 'ler do stdin',
           'com --stdin'). Translating it here as 'entrada padrão' breaks that
           convention and may confuse users looking for the '--stdin' option.
           Suggest keeping 'stdin' to match the dominant terminology.
         - suggest-msgstr: "não há suporte para escrita no stdin"

    199. "wrote %<PRIu32> objects while expecting %<PRIu32>"
         - score: 2
         - description: The translation is grammatically awkward: the past
           participle 'escritos' is placed before the noun, and 'quando esperado'
           lacks agreement and a natural verb form. A more idiomatic rendering
           would use a finite clause with proper agreement.
         - suggest-msgstr: "foram escritos %<PRIu32> objetos quando eram
           esperados %<PRIu32>"

For full review details, see the report JSON file

