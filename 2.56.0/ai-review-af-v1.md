🔍 Review Report

  - Review score: 99/100
  - Total entries: 6476
  - Perfect (no issue): 6257
  - With issues: 219

  - Critical (score 0): 0
  - Major (score 1): 27
  - Minor (score 2): 192

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (score < 3)

  1. "'%s' is not a .git file, error code %d"
     - score: 1
     - description: Word-order error: "nie 'n lêer .git nie" places the
       qualifier '.git' after the noun (lit. 'not a file .git'). Should be "'n
       .git-lêer" ('a .git file') as an Afrikaans compound noun.
     - suggest-msgstr: "'%s' is nie 'n .git-lêer nie, foutkode %d"

  2. "Invalid preceding regular expression"
     - score: 1
     - description: False-friend terminology: 'regular expression' rendered as
       'gereelde uitdrukking'; 'gereeld' means 'regular' in the sense of
       'frequent/routine', not the formal-language sense. Standard Afrikaans CS
       term is 'reguliere uitdrukking' (or 'reëlmatige uitdrukking', per the
       Afrikaans Wikipedia computer-terms list). This mistranslation is
       systematic (11 occurrences file-wide) and should be fixed everywhere.
     - suggest-msgstr: "Ongeldige voorafgaande reguliere uitdrukking"

  3. "Invalid regular expression"
     - score: 1
     - description: False-friend terminology: 'regular expression' rendered as
       'gereelde uitdrukking'; should be 'reguliere uitdrukking' (see related
       entries; systematic issue, 11 occurrences).
     - suggest-msgstr: "Ongeldige reguliere uitdrukking"

  4. "Merging is not possible because you have unmerged files."
     - score: 1
     - description: Grammar error: bare infinitive used as subject ('Saamsmelt
       is nie moontlik nie', lit. 'Merge is not possible'), an anglicism. Use
       the noun 'saamsmelting': 'Saamsmelting is nie moontlik nie'. The same
       pattern ('Vaslê', 'Herbaseer', 'Vooruitspoel', 'Omkeer', 'Trek') appears
       in 6 sibling entries file-wide and should be fixed together.
     - suggest-msgstr: "Saamsmelting is nie moontlik nie, omdat jy lêers het
       wat nie saamgesmelt is nie."

  5. "Premature end of regular expression"
     - score: 1
     - description: False-friend terminology: 'regular expression' rendered as
       'gereelde uitdrukking' (see related entries; systematic issue, 11
       occurrences). Use 'reguliere uitdrukking'.
     - suggest-msgstr: "Voortydige einde van reguliere uitdrukking"

  6. "Pulling is not possible because you have unmerged files."
     - score: 1
     - description: Grammar error: bare infinitive used as subject ('Trek is
       nie moontlik nie', lit. 'Pull is not possible'), an anglicism. Use the
       noun: 'Trekking is nie moontlik nie'.
     - suggest-msgstr: "Trekking is nie moontlik nie, omdat jy lêers het wat
       nie saamgesmelt is nie."

  7. "Rebasing is not possible because you have unmerged files."
     - score: 1
     - description: Grammar error: bare infinitive used as subject ('Herbaseer
       is nie moontlik nie'). Use the noun: 'Herbasering is nie moontlik nie'.
     - suggest-msgstr: "Herbasering is nie moontlik nie, omdat jy lêers het wat
       nie saamgesmelt is nie."

  8. "Regular expression too big"
     - score: 1
     - description: False-friend terminology: 'regular expression' rendered as
       'gereelde uitdrukking' (systematic issue, 11 occurrences). Use
       'reguliere uitdrukking'.
     - suggest-msgstr: "Reguliere uitdrukking te groot"

  9. "Reverting is not possible because you have unmerged files."
     - score: 1
     - description: Grammar error: bare infinitive used as subject ('Omkeer is
       nie moontlik nie', lit. 'Revert is not possible'), an anglicism. Use the
       noun: 'Omkering is nie moontlik nie'.
     - suggest-msgstr: "Omkering is nie moontlik nie, omdat jy lêers het wat
       nie saamgesmelt is nie."

  10. "Submodule path '%s': merged in '%s'\\n"
      - score: 1
      - description: Wrong verb and reversed reading: 'merged in '%s'' rendered
        as ''%s' ingesmelt' (lit. '%s' melted in), using 'insmelt', which is
        not the file's merge term ('saamsmelt'). The subject/object relation is
        inverted; use 'in '%s' saamgesmelt'.
      - suggest-msgstr: "Submodulepad '%s': in '%s' saamgesmelt\\n"

  11. "Switched to and reset branch '%s'\\n"
      - score: 1
      - description: Misleading Dutchism: 'reset' rendered as 'teruggestel'; in
        Afrikaans the compound 'terugstel' primarily means 'postpone', so the
        message reads as 'switched to branch '%s' and postponed it'. Use
        'herstel' (or the two-word 'terug gestel').
      - suggest-msgstr: "Oorgeskakel na tak '%s' en dit herstel\\n"

  12. "Thank you for filling out a Git bug report!\\nPlease answer the
        following questions to help us understand your issue.\\n\\nWhat did you
        do before the bug happened? (Steps to reproduce your issue)\\n\\nWhat
        did you expect to happen? (Expected behavior)\\n\\nWhat happened
        instead? (Actual behavior)\\n\\nWhat's different between what you
        expected and what actually happened?\\n\\nAnything else you want to
        add:\\n\\nPlease review the rest of the bug report below.\\nYou can
        delete any lines you don't wish to share.\\n"
      - score: 1
      - description: Ambiguous mistranslation: 'What happened instead?'
        rendered as 'Wat het eerder gebeur?', which most naturally reads as
        'What happened earlier?' ('eerder' primarily means 'earlier/rather').
        Use 'Wat het in plaas daarvan gebeur?'.
      - suggest-msgstr: "Dankie dat jy 'n Git-foutverslag invul!\\nBeantwoord
        asseblief die volgende vrae om ons te help om jou probleem te
        verstaan.\\n\\nWat het jy gedoen voordat die fout voorgekom het?
        (Stappe om jou probleem te herhaal)\\n\\nWat het jy verwag moes gebeur?
        (Verwagte gedrag)\\n\\nWat het in plaas daarvan gebeur? (Werklike
        gedrag)\\n\\nWat is die verskil tussen wat jy verwag het en wat werklik
        gebeur het?\\n\\nEnigiets anders wat jy wil byvoeg:\\n\\nHersien
        asseblief die res van die foutverslag hieronder.\\nJy kan enige reëls
        uitvee wat jy nie wil deel nie.\\n"

  13. "The -b/--binary option has been a no-op for long time, and\\nit will be
        removed. Please do not use it anymore."
      - score: 1
      - description: Garbled syntax: '-b/--binary option' rendered as '-b/opsie
        --binary', inserting the Afrikaans noun between the two option names
        and breaking up the pair. Use 'Die opsie -b/--binary' or 'Die
        -b/--binary-opsie' (cf. the correctly rendered '-m/-F/-c/-C-opsies' in
        the next entry).
      - suggest-msgstr: "Die opsie -b/--binary doen al lank niks nie, en\\ndit
        sal verwyder word. Moet dit asseblief nie meer gebruik nie."

  14. "The last gc run reported the following. Please correct the root
        cause\\nand remove %s\\nAutomatic cleanup will not be performed until
        the file is removed.\\n\\n%s"
      - score: 1
      - description: Non-standard word: 'run' rendered as 'lopie' in 12 entries
        ('gc-lopie', 'proeflopie', 'halveringslopie', 'droë lopie'); 'lopie' is
        not a standard Afrikaans word (the dictionary form for a test run is
        'proefloop'). For 'gc run' use 'gc-uitvoering'.
      - suggest-msgstr: "Die laaste gc-uitvoering het die volgende
        gerapporteer. Korrigeer asseblief die\\ngrondoorsaak en verwyder
        %s\\nOutomatiese opruiming sal nie uitgevoer word totdat die lêer
        verwyder is nie.\\n\\n%s"

  15. "Trailing backslash"
      - score: 1
      - description: Non-standard term and spelling: 'backslash' rendered as
        'trugstreep'; 'trug' is not an Afrikaans word (the base is 'terug').
        The established Afrikaans term is 'terugskuinsstreep' (used in
        Afrikaans technical documentation), or the loanword 'backslash'. Also,
        'Agterste' (rearmost) is an awkward rendering of 'trailing'.
      - suggest-msgstr: "Terugskuinsstreep aan die einde"

  16. "Unstaged changes after reset:"
      - score: 1
      - description: Several issues: (a) spelling error 'Ongeplaaste' — the
        past participle of 'plaas' is 'geplaas', attributive 'geplaasde' (cf.
        'Ongeplaasde veranderinge' in the adjacent entry); (b) 'terugstelling'
        primarily means 'postponement' in Afrikaans ('terugstel' = uitstel), so
        'after reset' reads as 'after postponement' — use 'herstelling'; (c)
        'changes' rendered as 'wysigings' here but as 'veranderinge' in the
        adjacent entry (and 'veranderinge' dominates file-wide, 97 vs 24
        lines); (d) temporal 'na' should be accented 'ná' (the adjacent entry
        gets it right).
      - suggest-msgstr: "Ongeplaasde veranderinge ná herstelling:"

  17. "WARNING: Cannot find items matched by: %s"
      - score: 1
      - description: Broken grammar: the stranded preposition 'met' is directly
        followed by the second 'nie' ('wat ooreenstem met nie'), leaving 'met'
        without an object and scrambling the double-negative construction. Use
        'wat hiermee ooreenstem nie'.
      - suggest-msgstr: "WAARSKUWING: Kan nie items vind wat hiermee ooreenstem
        nie: %s"

  18. "You're on a case-insensitive filesystem, and the remote you are\\ntrying
        to fetch from has references that only differ in casing. It\\nis
        impossible to store such references with the 'files' backend. You\\ncan
        either accept this as-is, in which case you won't be able to\\nstore
        all remote references on disk. Or you can alternatively\\nmigrate your
        repository to use the 'reftable' backend with the\\nfollowing
        command:\\n\\n    git refs migrate --ref-format=reftable\\n\\nPlease
        keep in mind that not all implementations of Git support this\\nnew
        format yet. So if you use tools other than Git to access
        this\\nrepository it may not be an option to migrate to reftables.\\n"
      - score: 1
      - description: Register inconsistency: formal 'U/u' is used throughout
        this message (7 times), while the rest of the translation uses informal
        'jy/jou'. This creates a jarring register switch for Afrikaans users.
        Use 'jy/jou' consistently.
      - suggest-msgstr: "Jy is op 'n hoofletter-onsensitiewe lêerstelsel, en
        die afgeleë waarvandaan\\njy probeer haal, het verwysings wat slegs in
        hoofletters verskil. Dit is\\nonmoontlik om sulke verwysings met die
        'files'-agterkant te stoor. Jy kan\\ndit óf aanvaar soos dit is, in
        welke geval jy nie alle afgeleë verwysings\\nop skyf sal kan stoor nie.
        Of jy kan alternatiewelik jou bewaarplek migreer\\nom die
        'reftable'-agterkant te gebruik met die volgende opdrag:\\n\\n    git
        refs migrate --ref-format=reftable\\n\\nHou asseblief in gedagte dat
        nog nie alle implementerings van Git hierdie\\nnuwe formaat ondersteun
        nie. As jy dus ander hulpmiddels as Git gebruik om\\ntoegang tot
        hierdie bewaarplek te kry, is migrasie na reftables dalk nie 'n opsie
        nie.\\n"

  19. "add a Signed-off-by trailer to each commit"
      - score: 1
      - description: Terminology inconsistency: 'trailer' is translated as
        'sleepreël' here, but as 'aanhangsel' in 11 other places. Unify to the
        dominant 'aanhangsel'.
      - suggest-msgstr: "voeg 'n Signed-off-by-aanhangsel by elke vaslegging"

  20. "add a Signed-off-by trailer to the commit message"
      - score: 1
      - description: Terminology inconsistency: 'trailer' is translated as
        'sleepreël' here, but as 'aanhangsel' in 11 other places. Unify to the
        dominant 'aanhangsel'.
      - suggest-msgstr: "voeg 'n Signed-off-by-aanhangsel by die
        vasleggingsboodskap"

  21. "alias '%s' changes environment variables.\\nYou can use '!git' in the
        alias to do this"
      - score: 1
      - description: Register inconsistency: formal 'U' is used here, while the
        rest of the translation uses informal 'jy/jou'. Use 'jy' for
        consistency.
      - suggest-msgstr: "alias '%s' verander omgewingsveranderlikes.\\nJy kan
        '!git' in die alias gebruik om dit te doen"

  22. "cannot read trailers files"
      - score: 1
      - description: Terminology inconsistency: 'trailers' is translated as
        'sleepreëllêers' here, but the dominant term in this file is
        'aanhangsel' (e.g., 'aanhangsel(s)', 'aksie as aanhangsel reeds
        bestaan'). Use 'aanhangsellêers'.
      - suggest-msgstr: "kan nie aanhangsellêers lees nie"

  23. "empty trailer token in trailer '%.*s'"
      - score: 1
      - description: Terminology inconsistency: 'trailer' is translated as
        'sleepreël' here, but the dominant term in this file is 'aanhangsel'
        (e.g., 'add custom trailer(s)' -> 'pasgemaakte aanhangsel(s)',
        'trailer' -> 'aanhangsel'). Use 'aanhangsel' consistently.
      - suggest-msgstr: "leë aanhangselteken in aanhangsel '%.*s'"

  24. "failed to stat '%s'"
      - score: 1
      - description: Mistranslation: 'stat' (the system call) is rendered as
        'lees' (read), which changes the meaning. Use 'stat op ... uitvoer' or
        'stat op ... doen' to match other 'stat' messages.
      - suggest-msgstr: "kon nie stat op '%s' uitvoer nie"

  25. "show diff in commit message template"
      - score: 1
      - description: Misspelling: 'sjabloon' (template) is written as 'jabloon'
        with the leading 's' missing, producing a non-word. The correct
        spelling is used elsewhere in the file (e.g., 'kon nie
        vasleggingsjabloon skryf nie', 'sjabloon-gids'). Note: the same typo
        also occurs outside this batch in 'sluit status in
        vasleggingsboodskapjabloon in' and 'gebruik gespesifiseerde
        jabloonlêer', which should read 'vasleggingsboodskapsjabloon' and
        'sjabloonlêer'.
      - suggest-msgstr: "wys verskil in vasleggingsboodskapsjabloon"

  26. "specify a strftime format suffix for the filename(s)"
      - score: 1
      - description: Malformed hybrid plural: 'filename(s)' is rendered as
        'lêernaam(name)', mixing the Afrikaans singular with an English
        parenthetical that is not a valid Afrikaans plural marker. Use the
        standard optional-plural notation 'lêernaam(e)' (cf. the singular
        sibling 'vir die lêernaam').
      - suggest-msgstr: "spesifiseer 'n strftime-formaatagtervoegsel vir die
        lêernaam(e)"

  27. "use specified template file"
      - score: 1
      - description: Spelling error: 'template' is rendered as 'jabloonlêer'
        here, but the correct and dominant spelling throughout the file is
        'sjabloon' (8 occurrences, e.g. 'kon nie vasleggingsjabloon skryf nie',
        'ignoreer sjabloon %s', 'kan nie sjabloon '%s' stat nie',
        'sjabloon-gids'). This was already noted in a previous batch review.
        Note: 'sluit status in vasleggingsboodskapjabloon in' elsewhere is
        missing the linking 's' ('vasleggingsboodskapsjabloon'). Use 'gebruik
        gespesifiseerde sjabloonlêer'.
      - suggest-msgstr: "gebruik gespesifiseerde sjabloonlêer"

-------------------------------------------------------------------

  28. "    The Cc list above has been expanded by additional\\n    addresses
        found in the patch commit message. By default\\n    send-email prompts
        before sending whenever this occurs.\\n    This behavior is controlled
        by the sendemail.confirm\\n    configuration setting.\\n\\n    For
        additional information, run 'git send-email --help'.\\n    To retain
        the current behavior, but squelch this message,\\n    run 'git config
        --global sendemail.confirm auto'.\\n\\n"
      - score: 2
      - description: Grammar issue: "vra send-email voor stuur" is
        ungrammatical Afrikaans; the preposition 'voor' needs a verbal noun or
        clause ("voordat gestuur word"). Suggested fix keeps the line layout
        intact.
      - suggest-msgstr: "    Die Cc-lys hierbo is uitgebrei met bykomende
        adresse\\n    wat in die lap se vasleggingsboodskap gevind is. By
        verstek\\n    vra send-email voordat gestuur word wanneer dit
        gebeur.\\n    Hierdie gedrag word deur die sendemail.confirm-\\n
        konfigurasie-instelling beheer.\\n\\n    Voer 'git send-email --help'
        uit vir meer inligting.\\n    Om die huidige gedrag te behou, maar
        hierdie boodskap te\\n    onderdruk, voer 'git config --global
        sendemail.confirm auto' uit.\\n\\n"

  29. "  Fetch URL: %s"
      - score: 2
      - description: Typographical error: double space in "Haal  URL: %s"
        (single space in msgid "Fetch URL: %s").
      - suggest-msgstr: "  Haal URL: %s"

  30. "%s has multiple values"
      - score: 2
      - description: Inconsistent terminology: 'multiple' is rendered here as
        'meervoudige' but the dominant rendering in the file is 'veelvuldig'
        (31 occurrences vs 2 for 'meervoudig'). Should follow the dominant form.
      - suggest-msgstr: "%s het veelvuldige waardes"

  31. "(mbox) Adding to: %s from line '%s'\\n"
      - score: 2
      - description: Misinterpreted mail header: in '(mbox) Adding to: %s ...'
        the 'to' refers to the email 'To:' header (source matches /^To:/), not
        the preposition 'to'. Rendering it as lowercase 'to' inside "Voeg to
        by" reads like a broken infinitive. Keep the header name: 'Voeg To by:'.
      - suggest-msgstr: "(mbox) Voeg To by: %s uit reël '%s'\\n"

  32. "--anonymize-map token cannot be empty"
      - score: 2
      - description: Word-order error: 'teken --anonymize-map kan nie leeg wees
        nie' inverts the relation; the token belongs to the --anonymize-map
        option. Should be "die --anonymize-map-teken kan nie leeg wees nie".
      - suggest-msgstr: "die --anonymize-map-teken kan nie leeg wees nie"

  33. ".git file absolute/relative path mismatch"
      - score: 2
      - description: Word-order error: '.git file' rendered as 'lêer .git'
        (noun after qualifier). Should be the Afrikaans compound noun
        '.git-lêer' (same issue appears in 6 related entries).
      - suggest-msgstr: ".git-lêer se absolute/relatiewe pad stem nie ooreen
        nie"

  34. ".git file broken"
      - score: 2
      - description: Word-order error: '.git file' rendered as 'lêer .git';
        should be '.git-lêer'.
      - suggest-msgstr: ".git-lêer is stukkend"

  35. ".git file incorrect"
      - score: 2
      - description: Word-order error: '.git file' rendered as 'lêer .git';
        should be '.git-lêer'.
      - suggest-msgstr: ".git-lêer is verkeerd"

  36. "<rev> required with '%s'"
      - score: 2
      - description: Placeholder inconsistency: '<rev>' is rendered as
        '<revisie>' here, but the dominant rendering across the file is
        '<hersiening>' (21 vs 3 lines; e.g. "'git <opdrag> [<hersiening>...] --
        [<lêer>...]'", 'git log [<opsies>] [<hersieningsreeks>] [[--]
        <pad>...]'). The same unification direction applies to the noun:
        'hersiening' dominates 'revisie' 68 vs 23 lines file-wide. Use
        '<hersiening>' for consistency.
      - suggest-msgstr: "<hersiening> word vereis met '%s'"

  37. "Cherry-pick currently in progress."
      - score: 2
      - description: Terminology choice: 'Cherry-pick' rendered as 'Kersiepluk'
        (lit. cherry-picking). Afrikaans has no cherry-picking idiom for
        selective choice; developers use the English term. Recommend keeping
        'Cherry-pick' for consistency with the command name.
      - suggest-msgstr: "Cherry-pick is tans aan die gang."

  38. "Cherry-picking is not possible because you have unmerged files."
      - score: 2
      - description: Terminology choice: 'Kersiepluk' for 'Cherry-picking' (see
        related entries); recommend keeping the English term.
      - suggest-msgstr: "Cherry-pick is nie moontlik nie, omdat jy lêers het
        wat nie saamgesmelt is nie."

  39. "Commit Body is:"
      - score: 2
      - description: Inconsistent terminology: 'Commit Body' rendered as
        'Vasleggingsinhoud' (commit content), while 'body' is consistently
        translated as 'liggaam' elsewhere in the file (e.g.
        'vasleggingsboodskapliggaam', 'die liggaam'). Should be
        'Vasleggingsliggaam is:'.
      - suggest-msgstr: "Vasleggingsliggaam is:"

  40. "Could not read from remote repository.\\n\\nPlease make sure you have
        the correct access rights\\nand the repository exists."
      - score: 2
      - description: Register inconsistency: uses the formal pronoun 'u' ('dat
        u die korrekte toegangsregte het') while the file predominantly uses
        the informal 'jy/jou' (about 250 lines vs about 26 'u' lines). This is
        the single most common Git error message, so consistency matters; unify
        on 'jy/jou'.
      - suggest-msgstr: "Kon nie van afgeleë bewaarplek lees nie.\\n\\nMaak
        asseblief seker dat jy die korrekte toegangsregte het\\nen dat die
        bewaarplek bestaan."

  41. "Dry-OK. Log says:"
      - score: 2
      - description: False-friend translation: 'Dry-' in 'Dry-OK. Log says:'
        refers to dry-run mode (source: $dry_run ? 'Dry-OK. Log says:' : 'OK.
        Log says:'), not to the adjective 'dry/wet' (Afrikaans 'droog'). Use
        the dry-run term 'Proefloop-OK' instead.
      - suggest-msgstr: "Proefloop-OK. Log sê:"

  42. "Dry-Sent %s"
      - score: 2
      - description: False-friend translation: 'Dry-Sent %s' means 'sent in
        dry-run mode' (source: $dry_run ? 'Dry-Sent %s' : 'Sent %s'); 'Droog
        gestuur' (dry-wet sense) is wrong. Use 'Proefloop gestuur' instead.
      - suggest-msgstr: "Proefloop gestuur %s"

  43. "EXPERIMENTAL: Pretty format revisions on demand"
      - score: 2
      - description: Inconsistent terminology: 'revisions' rendered as
        'revisies' (Dutch form); the file's established term is 'hersienings'
        (e.g. 'hersieningsreeks', 'hersieningsinvoer'). Use 'hersienings'.
      - suggest-msgstr: "EKSPERIMENTEEL: Formateer hersienings netjies op
        aanvraag"

  44. "Emit [broken] object attributes"
      - score: 2
      - description: Non-standard adjective: 'broken' rendered as 'gebreekte';
        the standard Afrikaans adjective is 'gebroke' (cf. 'gebroke hart').
        Alternatively use 'stukkend', the file's dominant rendering of 'broken'
        for corrupt objects.
      - suggest-msgstr: "Gee [gebroke] objekeienskappe uit"

  45. "Find symbolic names for given revs"
      - score: 2
      - description: Inconsistent terminology: 'revs' rendered as 'revisies'
        (Dutch form); the file's established term is 'hersienings'.
      - suggest-msgstr: "Vind simboliese name vir gegewe hersienings"

  46. "Finished dry-run migration of refs, the result can be found at '%s'\\n"
      - score: 2
      - description: Spelling error: 'dry-run' rendered as 'proeflopie'; the
        standard Afrikaans word is 'proefloop' (test run). The same misspelling
        appears in 3 more entries file-wide ('dry run', 'perform a dry-run
        without updating any refs', 'perform a non-destructive dry-run'); fix
        all together.
      - suggest-msgstr: "Proefloop-migrasie van verwysings voltooi; die
        resultaat kan by '%s' gevind word\\n"

  47. "Manage multiple working trees"
      - score: 2
      - description: Inconsistent terminology: 'multiple' rendered as
        'meervoudige' while the dominant rendering in the file is 'veelvuldig'
        (31 vs 2 occurrences). Should be 'veelvuldige werkbome'.
      - suggest-msgstr: "Bestuur veelvuldige werkbome"

  48. "Need to specify how to reconcile divergent branches."
      - score: 2
      - description: Grammar error: 'Moet spesifiseer hoe om ...' lacks a
        subject; 'moet' cannot stand alone as a sentence opener. Use 'Jy moet
        spesifiseer hoe om uiteenlopende takke te versoen.' or an imperative
        'Spesifiseer hoe om ...'.
      - suggest-msgstr: "Jy moet spesifiseer hoe om uiteenlopende takke te
        versoen."

  49. "Negative patterns are ignored in git attributes\\nUse '\\\\!' for
        literal leading exclamation."
      - score: 2
      - description: Inconsistent terminology: 'git attributes' rendered as
        'Git-attribute', keeping the English plural; the file's established
        term is 'attribuut' (e.g. 'ongeldige attribuutnaam'). Should be
        'Git-attribuute'.
      - suggest-msgstr: "Negatiewe patrone word in Git-attribuute
        geïgnoreer\\nGebruik '\\\\!' vir 'n letterlike voorste uitroepteken."

  50. "Send a collection of patches as emails"
      - score: 2
      - description: Questionable terminology: 'patch' rendered as 'lap'
        (Afrikaans for cloth/rag) throughout the file (about 100 entries),
        while 14 other entries keep 'patch' untranslated, so the file is
        internally inconsistent and 'lap' is unfamiliar as a computing term.
        Recommend a file-wide decision to keep 'patch' (common in Afrikaans
        technical writing).
      - suggest-msgstr: "Stuur 'n versameling patches as e-posse"

  51. "Show what revision and author last modified each line of a file"
      - score: 2
      - description: Inconsistent terminology: 'revision' rendered as 'revisie'
        (Dutch-leaning form) while the file's dominant term is 'hersiening' (68
        vs 23 occurrences; e.g. the bisect messages in this same batch use
        'hersienings'). Use 'hersiening'.
      - suggest-msgstr: "Wys watter hersiening en outeur elke reël van 'n lêer
        laaste gewysig het"

  52. "Specifying revisions and ranges for Git"
      - score: 2
      - description: Inconsistent terminology: 'revisions' rendered as
        'revisies' (Dutch-leaning form) while the file's dominant term is
        'hersienings' (68 vs 23 occurrences). Use 'hersienings'.
      - suggest-msgstr: "Spesifiseer hersienings en reekse vir Git"

  53. "Squash commit into empty head not supported yet"
      - score: 2
      - description: Missing indefinite articles: 'Saampers van vaslegging in
        leë kop' needs 'n' before both nouns: 'Saampers van 'n vaslegging in 'n
        leë kop'.
      - suggest-msgstr: "Saampers van 'n vaslegging in 'n leë kop word nog nie
        ondersteun nie"

  54. "Submodule work tree '%s' contains a .git directory. This will be
        replaced with a .git file by using absorbgitdirs."
      - score: 2
      - description: Word-order anglicism (systematic, 6+ entries): 'a .git
        directory'/'a .git file' rendered as ''n gids .git'/'n lêer .git' with
        the proper noun trailing; Afrikaans requires the compound forms
        '.git-gids'/'.git-lêer'.
      - suggest-msgstr: "Submodule-werkboom '%s' bevat 'n .git-gids. Dit sal
        met behulp van absorbgitdirs deur 'n .git-lêer vervang word."

  55. "Submodules changed but not updated:"
      - score: 2
      - description: Inconsistent terminology: 'updated' rendered as
        'opgedateer' (6 lines file-wide) while the dominant rendering is
        'bygewerk' (33 lines, e.g. 'Successfully rebased and updated %s' in
        this same batch). Use 'bygewerk'.
      - suggest-msgstr: "Submodules verander maar nie bygewerk nie:"

  56. "The bundle file format"
      - score: 2
      - description: Inconsistent terminology: 'bundle' rendered as 'bundel'
        here but as 'bondel' in 44 other entries (e.g. 'The bundle contains
        this ref:' in this same batch); unify on the dominant 'bondel'.
      - suggest-msgstr: "Die bondellêerformaat"

  57. "The bundle uses this hash algorithm: %s"
      - score: 2
      - description: Inconsistent terminology and non-standard coinage: 'hash'
        rendered as 'huts' (18 lines, e.g. 'hutsalgoritme', 'hutswaarde') while
        other entries keep 'hash' ('onbekende hash-algoritme', 'hash stem nie
        ooreen nie'); 'huts' is not an established Afrikaans computing term.
        Use 'hash-algoritme'.
      - suggest-msgstr: "Die bondel gebruik hierdie hash-algoritme: %s"

  58. "The destination IMAP folder is not properly defined."
      - score: 2
      - description: Word-order anglicism: 'the destination IMAP folder'
        rendered as 'Die bestemming-IMAP-vouer' (English modifier-first order,
        missing linking element); the natural Afrikaans compound is 'Die
        IMAP-bestemmingsvouer'.
      - suggest-msgstr: "Die IMAP-bestemmingsvouer is nie behoorlik gedefinieer
        nie."

  59. "The permissions on your socket directory are too loose; other\\nusers
        may be able to read your cached credentials. Consider
        running:\\n\\n\\tchmod 0700 %s"
      - score: 2
      - description: Register inconsistency: uses the formal pronoun 'u' ('u
        sokgids', 'u gekaste geloofsbriewe') while the file predominantly
        addresses the user informally with 'jy/jou' (e.g. all surrounding
        entries in this batch). Unify on 'jou'.
      - suggest-msgstr: "Die toestemmings op jou sokgids is te los; ander
        gebruikers\\nkan dalk jou gekaste geloofsbriewe lees. Oorweeg om die
        volgende uit te voer:\\n\\n\\tchmod 0700 %s"

  60. "URL '%s' uses plaintext credentials"
      - score: 2
      - description: Inconsistent terminology: 'credentials' rendered as
        'bewyse' here and as 'gebruikersbewyse'/'aanmeldbewyse' (3 lines
        total), but as 'geloofsbriewe' elsewhere (e.g. 'u gekaste
        geloofsbriewe', 'slaan opsoek van geloofsbriewe oor'). 'geloofsbriewe'
        is the more established Afrikaans computing term; unify on it.
      - suggest-msgstr: "URL '%s' gebruik gewone-teks-geloofsbriewe"

  61. "Unable to find %s revision in submodule path '%s'"
      - score: 2
      - description: Inconsistent terminology: 'revision' rendered as 'revisie'
        (Dutch-leaning form) while the file's dominant term is 'hersiening' (68
        vs 23 occurrences); the same form appears in 'Kan nie huidige revisie
        in submodulepad '%s' vind nie' in this batch. Use 'hersiening'.
      - suggest-msgstr: "Kan nie hersiening %s in submodulepad '%s' vind nie"

  62. "Unable to write index."
      - score: 2
      - description: Missing definite article: 'Kan nie indeks skryf nie' needs
        'die indeks'. The article is dropped systematically in terse error
        messages ('Kan nie huidige werkgids lees nie', 'Kan nie absolute pad
        van Git-gids bepaal nie', 'Kan nie nuwe indekslêer skryf nie', 'Sou
        weier om huidige werkgids te verwyder'); idiomatic Afrikaans requires
        the article.
      - suggest-msgstr: "Kan nie die indeks skryf nie."

  63. "Unknown hash algorithm"
      - score: 2
      - description: Inconsistent terminology and non-standard coinage: 'hash'
        rendered as 'huts' (18 lines file-wide) while other entries keep 'hash'
        (e.g. 'onbekende hash-algoritme '%s'', 'hash stem nie ooreen nie');
        'huts' is not an established Afrikaans computing term. Use
        'hash-algoritme'.
      - suggest-msgstr: "Onbekende hash-algoritme"

  64. "Updated %d path from %s"
      - score: 2
      - description: Inconsistent terminology: 'updated' rendered as
        'opgedateer' while the file's dominant term is 'bygewerk' (33 lines vs
        12 'opdateer'-family lines). Related occurrences: 'Updated %d path(s)
        from the index', the four 'Updates were rejected...' messages
        ('Opdaterings'), 'You cannot update a remote ref...', and 'sedert die
        laaste uitcheck opgedateer is' in this batch. Unify on 'bygewerk'
        (noun: 'bywerking').
      - msgid-plural: "Updated %d paths from %s"
      - suggest-msgstr: [0]="%d pad bygewerk vanaf %s", [1]="%d paaie bygewerk
        vanaf %s"

  65. "Updated preimage for '%s'"
      - score: 2
      - description: Confusing coinage: 'preimage' rendered as 'voor-beeld',
        which is visually identical to 'voorbeeld' (example) and will mislead
        readers. Keep the technical term 'preimage' untranslated.
      - suggest-msgstr: "Het preimage vir '%s' bygewerk"

  66. "You are attempting to fetch %s, which is in the commit graph file but
        not in the object database.\\nThis is probably due to repo
        corruption.\\nIf you are attempting to repair this repo corruption by
        refetching the missing object, use 'git fetch --refetch' with the
        missing object."
      - score: 2
      - description: Register inconsistency: uses the formal pronoun 'U'/'u'
        while the file predominantly addresses the user informally with
        'jy/jou' (all surrounding entries in this batch). Unify on 'jy'.
      - suggest-msgstr: "Jy probeer %s haal, wat in die vasleggingsgrafieklêer
        is, maar nie in die objekdatabasis nie.\\nDit is waarskynlik weens
        korrupsie van die bewaarplek.\\nAs jy probeer om hierdie korrupsie te
        herstel deur die ontbrekende objek weer te haal, gebruik 'git fetch
        --refetch' met die ontbrekende objek."

  67. "You are in the middle of an am session -- cannot amend."
      - score: 2
      - description: Unidiomatic and internally inconsistent: 'an am session'
        rendered as ''n sessie van am', while the very next entry ('You are in
        the middle of an am session.') correctly uses the compound ''n
        am-sessie'. Unify on 'am-sessie'.
      - suggest-msgstr: "Jy is in die middel van 'n am-sessie -- kan nie wysig
        nie."

  68. "You have not concluded your notes merge (%s exists)."
      - score: 2
      - description: Inconsistent terminology: 'concluded' rendered as
        'afgehandel' here and in 'You have not concluded your previous notes
        merge...', but as 'voltooi' in the parallel cherry-pick/merge variants
        of this message family in the same batch. Unify on 'voltooi'.
      - suggest-msgstr: "Jy het nie jou notas-saamsmelting voltooi nie (%s
        bestaan)."

  69. "Your local changes to the following files would be overwritten by
        merge:\\n  %s"
      - score: 2
      - description: Tense/mood inconsistency: this message uses conditional
        'sou' (would be), while all other 'would be overwritten' messages in
        this file use future 'sal' (will be). Use 'sal' for consistency with
        the rest of the file.
      - suggest-msgstr: "Jou plaaslike veranderinge aan die volgende lêers sal
        deur saamsmelting oorskryf word:\\n  %s"

  70. "a notes merge into %s is already in-progress at %s"
      - score: 2
      - description: Spelling/compounding inconsistency: 'notes merge' is
        rendered as the closed compound 'notasaamsmelting', while other places
        use the hyphenated form 'notas-saamsmelting'. Use the hyphenated form
        for readability and consistency.
      - suggest-msgstr: "'n notas-saamsmelting na %s is reeds aan die gang by
        %s"

  71. "apply options and merge options cannot be used together"
      - score: 2
      - description: Terminology inconsistency: 'merge options' is rendered as
        'merge-opsies', while 'merge' is consistently translated as 'saamsmelt'
        elsewhere (e.g., 'saamsmeltvaslegging', 'saamsmelting'). Use
        'saamsmelt-opsies'.
      - suggest-msgstr: "apply-opsies en saamsmelt-opsies kan nie saam gebruik
        word nie"

  72. "argument to --packfile must be a valid hash (got '%s')"
      - score: 2
      - description: Terminology inconsistency: 'hash' is kept as English here,
        while the file predominantly uses 'huts' (e.g., 'hutsalgoritme',
        'hutswaarde'). Use 'huts' for consistency.
      - suggest-msgstr: "argument vir --packfile moet 'n geldige huts wees (het
        '%s' gekry)"

  73. "bad --ignore-submodules argument: %s"
      - score: 2
      - description: Terminology inconsistency: 'bad --ignore-submodules
        argument' is rendered as 'ongeldige argument', while other 'bad ...
        argument' messages use 'slegte argument' (e.g., 'slegte argument
        --color-moved', 'slegte argument --word-diff'). Use 'slegte argument'.
      - suggest-msgstr: "slegte argument --ignore-submodules: %s"

  74. "bad boolean config value '%s' for '%s'"
      - score: 2
      - description: Spelling inconsistency: 'boolean' is rendered as 'Boolese'
        here, while the dominant form in this file is 'Booleaanse' (e.g.,
        'ongeldige Booleaanse waarde', 'slegte Booleaanse omgewingswaarde').
        Use 'Booleaanse'.
      - suggest-msgstr: "slegte Booleaanse konfigurasiewaarde '%s' vir '%s'"

  75. "bad revision '%s'"
      - score: 2
      - description: Terminology inconsistency: 'revision' is rendered as
        'revisie' here, while the dominant form throughout the file is
        'hersiening' (e.g., 'hersieningslys', 'geldige hersiening'). Use
        'hersiening'.
      - suggest-msgstr: "slegte hersiening '%s'"

  76. "bisect run success"
      - score: 2
      - description: Grammar: 'bisect run success' is rendered as
        'halveringslopie suksesvol', which lacks a copula and reads like a
        fragment. Use 'halveringslopie was suksesvol' or 'halveringslopie het
        geslaag' for a complete sentence.
      - suggest-msgstr: "halveringslopie was suksesvol"

  77. "branch with --recurse-submodules can only be used if
        submodule.propagateBranches is enabled"
      - score: 2
      - description: Terminology inconsistency: the noun 'branch' in the middle
        of the sentence is left in English, while the file consistently
        translates it as 'tak'. Use 'tak'.
      - suggest-msgstr: "tak met --recurse-submodules kan slegs gebruik word as
        submodule.propagateBranches geaktiveer is"

  78. "buffer --batch output"
      - score: 2
      - description: Awkward word order: 'buffer uitvoer --batch' places the
        object awkwardly after the verb. Use the compound '--batch-uitvoer' as
        the object for natural Afrikaans word order.
      - suggest-msgstr: "buffer --batch-uitvoer"

  79. "cannot add a submodule of a different hash algorithm"
      - score: 2
      - description: Terminology inconsistency: 'hash algorithm' is rendered as
        'hash-algoritme', while the file predominantly uses 'hutsalgoritme'.
        Use 'hutsalgoritme' for consistency.
      - suggest-msgstr: "kan nie 'n submodule met 'n ander hutsalgoritme byvoeg
        nie"

  80. "cannot chdir to '%s'"
      - score: 2
      - description: Terminology inconsistency: 'chdir' is kept as English
        here, while the equivalent 'cannot change to' is translated as 'kan nie
        na ... verander nie'. Use 'verander' for consistency.
      - suggest-msgstr: "kan nie na '%s' verander nie"

  81. "cannot do a partial commit during an am session."
      - score: 2
      - description: Terminology inconsistency: 'am session' is rendered as
        'sessie van am', while other places use the compound 'am-sessie'. Use
        'am-sessie' for consistency.
      - suggest-msgstr: "kan nie 'n gedeeltelike vaslegging tydens 'n am-sessie
        doen nie."

  82. "cannot opendir '%s'"
      - score: 2
      - description: Terminology inconsistency: 'opendir' is kept as English
        with an awkward 'doen' construction. Translate as 'gids ... openmaak'
        for natural Afrikaans.
      - suggest-msgstr: "kan nie gids '%s' openmaak nie"

  83. "cannot readlink '%s'"
      - score: 2
      - description: Terminology inconsistency: 'readlink' is kept as English.
        For consistency with other system-call verbs (e.g., 'kan nie stat op
        ... doen nie'), use 'kan nie readlink op ... doen nie' or translate the
        concept.
      - suggest-msgstr: "kan nie readlink op '%s' doen nie"

  84. "cannot rebase: You have unstaged changes."
      - score: 2
      - description: Spelling inconsistency: 'unstaged changes' is rendered as
        'ongeplaasde veranderinge' here, but the correct Afrikaans adjectival
        form is 'ongeplaaste' (without the extra 'd'), and the dominant term
        for 'changes' in this context is 'wysigings' (e.g., 'ongeplaaste
        wysigings'). Use 'ongeplaaste wysigings'.
      - suggest-msgstr: "kan nie herbaseer nie: Jy het ongeplaaste wysigings."

  85. "cannot stat template '%s'"
      - score: 2
      - description: Inconsistent phrasing for 'stat': other 'stat' messages
        use 'kan nie stat op ... doen nie', while this one places 'stat' at the
        end ('kan nie sjabloon ... stat nie'). Use the consistent phrasing.
      - suggest-msgstr: "kan nie stat op sjabloon '%s' doen nie"

  86. "cannot use split index with a sparse index"
      - score: 2
      - description: Terminology inconsistency: 'split index' is rendered as
        'verdeelde indeks' here, but as 'gesplitste indeks' elsewhere in the
        same batch. Use 'gesplitste indeks' consistently.
      - suggest-msgstr: "kan nie gesplitste indeks met 'n yl indeks gebruik nie"

  87. "control recursive pushing of submodules"
      - score: 2
      - description: Terminology inconsistency: 'recursive' is rendered as
        'herhalende' here, but as 'rekursiewe' elsewhere (e.g., 'beheer
        rekursiewe haal van submodules'). Use 'rekursiewe'.
      - suggest-msgstr: "beheer rekursiewe stoot van submodules"

  88. "core.splitIndex is set to false; remove or change it, if you really want
        to enable split index"
      - score: 2
      - description: Terminology inconsistency: 'split index' is rendered as
        'gesplete indeks' here, but as 'gesplitste indeks' and 'verdeelde
        indeks' elsewhere. Use 'gesplitste indeks' consistently.
      - suggest-msgstr: "core.splitIndex is op false gestel; verwyder of
        verander dit as jy regtig gesplitste indeks wil aktiveer"

  89. "corrupted bitmap index file (too short to fit hash cache)"
      - score: 2
      - description: Terminology inconsistency: 'hash cache' is rendered as
        'hash-kas', while the file predominantly uses 'huts' (e.g.,
        'hutsweergawe', 'hutsalgoritme'). Use 'hutskas'.
      - suggest-msgstr: "korrupte bitmap-indekslêer (te kort om hutskas te
        bevat)"

  90. "could not apply %s... %s"
      - score: 2
      - description: Punctuation/formatting: the ellipsis in the source is part
        of the commit range placeholder ('%s... %s'), but the translation
        places it after the verb ('kon nie %s toepas nie... %s'), changing the
        syntax. Keep the ellipsis between the two placeholders.
      - suggest-msgstr: "kon nie %s... %s toepas nie"

  91. "could not cd home '%s'"
      - score: 2
      - description: Terminology inconsistency: 'cd' is kept as English here,
        while equivalent directory-change messages are translated as 'verander'
        or 'gaan na'. Use a natural Afrikaans phrase.
      - suggest-msgstr: "kon nie na tuisgids '%s' verander nie"

  92. "could not read bundle '%s'"
      - score: 2
      - description: Terminology inconsistency: 'bundle' is rendered as
        'bundel' here, but the dominant translation in this file is 'bondel'
        (e.g., 'bondelformaatweergawe', 'bondelbesonderhede', 'bondelmodus',
        'bondel-URI'). Use 'bondel' consistently.
      - suggest-msgstr: "kon nie bondel '%s' lees nie"

  93. "could not revert %s... %s"
      - score: 2
      - description: Punctuation/formatting: the ellipsis in the source is part
        of the commit range placeholder ('%s... %s'), but the translation
        places it after the verb ('kon nie %s omkeer nie... %s'), changing the
        syntax. Keep the ellipsis between the two placeholders.
      - suggest-msgstr: "kon nie %s... %s omkeer nie"

  94. "create a shallow clone truncated to the specified number of revisions"
      - score: 2
      - description: Terminology inconsistency: 'revisions' is rendered as
        'revisies' here, but the dominant translation in this file is
        'hersiening' (e.g., 'hersieningsreeks', 'geldige hersiening'). Use
        'hersienings'.
      - suggest-msgstr: "skep 'n vlak kloon, afgekap tot die gespesifiseerde
        aantal hersienings"

  95. "dereference tags in the input (internal use)"
      - score: 2
      - description: Terminology inconsistency: 'dereference' is rendered as
        'derefereer' here, but as 'herlei' in the very next entry 'dereference
        tags into object IDs'. Use 'herlei' consistently for a natural
        Afrikaans rendering.
      - suggest-msgstr: "herlei etikette in die invoer (interne gebruik)"

  96. "during repack, collect pack-files of smaller size into a batch that is
        larger than this size"
      - score: 2
      - description: Terminology inconsistency: 'repack' is rendered as
        'herverpakking' here, but the dominant verb form in this file is
        'herpak' (e.g., 'kan nie herpak om op te ruim nie', 'herpak alle ander
        pakke'). Use 'herpak' consistently.
      - suggest-msgstr: "versamel tydens herpak kleiner paklêers in 'n bondel
        wat groter as hierdie grootte is"

  97. "edit note message in editor"
      - score: 2
      - description: Terminology inconsistency: 'edit' is rendered as
        'redigeer' here, but as 'wysig' throughout the rest of the file (e.g.,
        'wysig die vasleggingsboodskap', 'wysig lêers ter plaatse'). Use
        'wysig' consistently.
      - suggest-msgstr: "wysig notaboodskap in die redigeerder"

  98. "enable or disable split index"
      - score: 2
      - description: Terminology inconsistency: 'split index' is rendered as
        'gesplete indeks' here, but as 'gesplitste indeks' and 'verdeelde
        indeks' elsewhere. Use 'gesplitste indeks' consistently.
      - suggest-msgstr: "aktiveer of deaktiveer gesplitste indeks"

  99. "error preparing revisions"
      - score: 2
      - description: Terminology inconsistency: 'revisions' is rendered as
        'revisies' here, but the dominant translation in this file is
        'hersening'/'hersienings' (e.g., 'hersieningsreeks', 'geldige
        hersiening'). Use 'hersienings'.
      - suggest-msgstr: "fout met voorbereiding van hersienings"

  100. "failed to delete '%s'"
       - score: 2
       - description: Terminology inconsistency: 'delete' is rendered as
         'uitvee' here, but the dominant translations in this file are 'skrap'
         and 'verwyder' (e.g., 'skrap tak', 'verwyder die stroomop-inligting').
         Use 'skrap' or 'verwyder' consistently.
       - suggest-msgstr: "kon nie '%s' skrap nie"

  101. "failed to fetch bundles from '%s'"
       - score: 2
       - description: Terminology inconsistency: 'bundles' is rendered as
         'bundels' here, but the dominant translation in this file is 'bondel'
         (e.g., 'bondelformaatweergawe', 'bondelbesonderhede', 'bondel-URI').
         Use 'bondels' or 'bondel' consistently.
       - suggest-msgstr: "kon nie bondels vanaf '%s' haal nie"

  102. "failed to finalize '%s'"
       - score: 2
       - description: Terminology inconsistency: 'finalize' is rendered as
         'finaliseer' here, but as 'afhandel' elsewhere in this file (e.g.,
         'kon nie ODB-transaksie afhandel nie', 'kon nie notasaamsmelting
         afhandel nie'). Use 'afhandel' consistently.
       - suggest-msgstr: "kon nie '%s' afhandel nie"

  103. "failed to get default branch for '%s'"
       - score: 2
       - description: Spelling/hyphenation inconsistency: 'default branch' is
         rendered as 'verstektak' here, but 'default branch name' is rendered
         as 'verstek-taknaam' elsewhere. Use consistent hyphenation, e.g.,
         'verstek-tak'.
       - suggest-msgstr: "kon nie verstek-tak vir '%s' kry nie"

  104. "failed to run 'git status' on '%s'"
       - score: 2
       - description: Terminology inconsistency: 'run' is rendered as 'laat
         loop' here, but as 'uitvoer' throughout the rest of the file (e.g.,
         'kon nie opdrag uitvoer nie', 'kon nie systemctl uitvoer nie'). Use
         'uitvoer' consistently.
       - suggest-msgstr: "kon nie 'git status' op '%s' uitvoer nie"

  105. "failed to setup revision walk"
       - score: 2
       - description: Terminology inconsistency: 'revision' is rendered as
         'revisie' here, but the dominant translation in this file is
         'hersiening' (e.g., 'hersieningsreeks', 'geldige hersiening'). Use
         'hersiening'.
       - suggest-msgstr: "kon nie hersiening-deurloop opstel nie"

  106. "failed to stat '%*s%s%s'"
       - score: 2
       - description: Inconsistent phrasing for 'stat': other 'stat' messages
         use 'kon nie stat op ... doen/uitvoer nie', while this one places
         'stat' at the end ('kon nie ... stat nie'). Use the consistent
         phrasing.
       - suggest-msgstr: "kon nie stat op '%*s%s%s' uitvoer nie"

  107. "failed utime() on '%s'"
       - score: 2
       - description: Inconsistent word order for 'utime() failed': the sibling
         entry uses 'utime() op %s het misluk', but this one places the object
         before the preposition ('utime() het misluk op %s'). Use the
         consistent phrasing.
       - suggest-msgstr: "utime() op '%s' het misluk"

  108. "fd"
       - score: 2
       - description: Terminology inconsistency: 'fd' (file descriptor) is
         translated as 'lb' here, but elsewhere in this file it is kept as 'fd'
         (e.g., 'kon nie fd uit pyp skep nie', 'kon nie helper se afvoer-fd
         dupliseer nie'). Keep 'fd' or use the full term 'lêerbeskrywer'.
       - suggest-msgstr: "fd"

  109. "force creation, move/rename, deletion"
       - score: 2
       - description: Terminology inconsistency: 'force' is rendered as
         'forseer' here, but the dominant translation in this file is 'dwing'
         (e.g., 'dwing skepping af', 'dwing oorskrywing af', 'dwing opdaterings
         af'). Use 'dwing' consistently.
       - suggest-msgstr: "dwing skepping, skuif/hernoeming, skrapping af"

  110. "force edit of commit"
       - score: 2
       - description: Terminology inconsistency: 'edit' is rendered as
         'redigering' here, but the dominant translation in this file is
         'wysig' (e.g., 'wysig die vasleggingsboodskap', 'wysig lêers ter
         plaatse'). Use 'wysiging' for the noun.
       - suggest-msgstr: "dwing wysiging van vaslegging af"

  111. "force edit of tag message"
       - score: 2
       - description: Terminology inconsistency: 'edit' is rendered as
         'redigering' here, but the dominant translation in this file is
         'wysig' (e.g., 'wysig die vasleggingsboodskap', 'wysig lêers ter
         plaatse'). Use 'wysiging' for the noun.
       - suggest-msgstr: "dwing wysiging van etiketboodskap af"

  112. "git cat-file (--textconv | --filters)\\n
         [<rev>:<path|tree-ish> | --path=<path|tree-ish> <rev>]"
       - score: 2
       - description: Placeholder inconsistency: the '<rev>' placeholder is
         rendered as '<revisie>' here (twice), but the dominant rendering
         across the file is '<hersiening>' (21 vs 3 lines; e.g. 'git log
         [<opsies>] [<hersieningsreeks>] [[--] <pad>...]', 'git fast-export
         [<opsies>] [<hersieningsreeks>] [[--] <pad>...]', "'git <opdrag>
         [<hersiening>...] -- [<lêer>...]'"; the only other '<revisie>'
         occurrences are the two sibling 'git cat-file' usage lines flagged
         alongside this one). Use '<hersiening>' for consistency.
       - suggest-msgstr: "git cat-file (--textconv | --filters)\\n
         [<hersiening>:<pad|boomagtige> | --path=<pad|boomagtige> <hersiening>]"

  113. "git grep [<options>] [-e] <pattern> [<rev>...] [[--] <path>...]"
       - score: 2
       - description: Placeholder inconsistency: the '<rev>' placeholder is
         left untranslated here, but the file's established rendering is
         '<hersiening>' (21 lines, e.g. "'git <opdrag> [<hersiening>...] --
         [<lêer>...]'", 'git log [<opsies>] [<hersieningsreeks>] [[--]
         <pad>...]', 'git fast-export [<opsies>] [<hersieningsreeks>]').
         Translate it as '<hersiening>' for consistency.
       - suggest-msgstr: "git grep [<opsies>] [-e] <patroon> [<hersiening>...]
         [[--] <pad>...]"

  114. "git hash-object [-t <type>] [-w] --stdin-paths [--no-filters]"
       - score: 2
       - description: Terminology inconsistency: the <type> placeholder is
         rendered as <soort> here, but the dominant translation in this file is
         <tipe> (e.g., 'git cat-file <tipe> <objek>', '--type=<tipe>', '<tipe>
         <objek>-modus'). Use <tipe> consistently.
       - suggest-msgstr: "git hash-object [-t <tipe>] [-w] --stdin-paths
         [--no-filters]"

  115. "git hash-object [-t <type>] [-w] [--path=<file> | --no-filters]\\n
         [--stdin [--literally]] [--] <file>..."
       - score: 2
       - description: Terminology inconsistency: the <type> placeholder is
         rendered as <soort> here, but the dominant translation in this file is
         <tipe> (e.g., 'git cat-file <tipe> <objek>', '--type=<tipe>', '<tipe>
         <objek>-modus'). Use <tipe> consistently.
       - suggest-msgstr: "git hash-object [-t <tipe>] [-w] [--path=<lêer> |
         --no-filters]\\n                [--stdin [--literally]] [--] <lêer>..."

  116. "git init [-q | --quiet] [--bare] [--template=<template-directory>]\\n
         [--separate-git-dir <git-dir>] [--object-format=<format>]\\n
         [--ref-format=<format>]\\n         [-b <branch-name> |
         --initial-branch=<branch-name>]\\n         [--shared[=<permissions>]]
         [<directory>]"
       - score: 2
       - description: Capitalization inconsistency: the <git-dir> placeholder
         is rendered as <Git-gids> (capital G), but 'git' is consistently
         lowercased in other compound terms (e.g., 'git-opdragte') and the
         --git-dir option keeps 'git-dir' lowercase. Use <git-gids> or <gids>
         consistently.
       - suggest-msgstr: "git init [-q | --quiet] [--bare]
         [--template=<sjabloongids>]\\n         [--separate-git-dir <git-gids>]
         [--object-format=<formaat>]\\n         [--ref-format=<formaat>]\\n
         [-b <taknaam> | --initial-branch=<taknaam>]\\n
         [--shared[=<toestemmings>]] [<gids>]"

  117. "git receive-pack <git-dir>"
       - score: 2
       - description: Capitalization inconsistency: the <git-dir> placeholder
         is rendered as <Git-gids> (capital G), but 'git' is consistently
         lowercased in other compound terms (e.g., 'git-opdragte') and the
         --git-dir option keeps 'git-dir' lowercase. Use <git-gids> or <gids>
         consistently.
       - suggest-msgstr: "git receive-pack <git-gids>"

  118. "git show-ref --verify [-q | --quiet] [-d | --dereference]\\n
         [-s | --hash[=<n>]] [--abbrev[=<n>]]\\n             [--] [<ref>...]"
       - score: 2
       - description: Terminology inconsistency: 'hash' is rendered as
         'hutsing' here, but elsewhere it is kept as 'hash' (e.g., 'hash stem
         nie ooreen nie', 'wys hash en onderwerp') or translated as 'huts'
         (e.g., 'hutsalgoritme'). Use a consistent form, preferably 'huts' or
         keep the English 'hash'.
       - suggest-msgstr: "huts"

  119. "git version:\\n"
       - score: 2
       - description: Capitalization inconsistency: 'git' is rendered as 'Git'
         (capital G) here, but it is consistently lowercased in compound terms
         elsewhere (e.g., 'git-opdragte', 'git-diff', 'gitgids'). Use lowercase
         'git-weergawe' for consistency.
       - suggest-msgstr: "git-weergawe:\\n"

  120. "git: '%s' is not a git command. See 'git --help'."
       - score: 2
       - description: Capitalization inconsistency: 'git command' is rendered
         as 'Git-opdrag' (capital G), but 'git' is consistently lowercased in
         compound terms elsewhere (e.g., 'git-opdragte', 'git-diff'). Use
         lowercase 'git-opdrag' for consistency.
       - suggest-msgstr: "git: '%s' is nie 'n git-opdrag nie. Sien 'git
         --help'."

  121. "header"
       - score: 2
       - description: Terminology inconsistency: 'header' is rendered as
         'kopreël' here, but the dominant translation in this file is 'kopstuk'
         (e.g., 'brokkopstuk', 'kopstuk van git diff', 'inkonsekwente
         kopstukreëls'). Use 'kopstuk' consistently.
       - suggest-msgstr: "kopstuk"

  122. "hint: Waiting for your editor to close the file...%c"
       - score: 2
       - description: Register inconsistency: the translation uses the formal
         pronoun 'u' ('u redigeerder'), but the rest of the file consistently
         addresses the user informally with 'jou'/'jy' (e.g., 'jou
         veranderinge', 'jou konfigurasie', 'Jy is in die middel'). Use 'jou'
         to match the dominant register.
       - suggest-msgstr: "wenk: Wag vir jou redigeerder om die lêer te
         sluit...%c"

  123. "ignoring suspicious submodule name: %s"
       - score: 2
       - description: Voice inconsistency: the source uses the active
         participle 'ignoring' and all sibling entries use the active form
         'ignoreer ...', but this entry switches to passive ('word
         geïgnoreer'). Use the active form for consistency.
       - suggest-msgstr: "ignoreer verdagte submodulenaam: %s"

  124. "in the working copy of '%s', CRLF will be replaced by LF the next time
         Git touches it"
       - score: 2
       - description: Capitalization inconsistency: 'Git' is capitalized here
         ('dat Git dit aanraak'), but 'git' is consistently lowercased
         elsewhere when not at the start of a sentence (e.g., 'git-opdragte',
         'gitgids'). Use lowercase 'git' for consistency.
       - suggest-msgstr: "in die werkkopie van '%s' sal CRLF deur LF vervang
         word die volgende keer dat git dit aanraak"

  125. "in the working copy of '%s', LF will be replaced by CRLF the next time
         Git touches it"
       - score: 2
       - description: Capitalization inconsistency: 'Git' is capitalized here
         ('dat Git dit aanraak'), but 'git' is consistently lowercased
         elsewhere when not at the start of a sentence (e.g., 'git-opdragte',
         'gitgids'). Use lowercase 'git' for consistency.
       - suggest-msgstr: "in die werkkopie van '%s' sal LF deur CRLF vervang
         word die volgende keer dat git dit aanraak"

  126. "include Git version"
       - score: 2
       - description: Capitalization inconsistency: 'Git' is capitalized here
         ('Git-weergawe'), but 'git' is consistently lowercased in compound
         terms elsewhere (e.g., 'git-weergawe' in the command usage,
         'git-opdragte', 'gitgids'). Use lowercase 'git-weergawe' for
         consistency.
       - suggest-msgstr: "sluit git-weergawe in"

  127. "include Git's build options"
       - score: 2
       - description: Capitalization inconsistency: 'Git' is capitalized here
         ('Git se bou-opsies'), but 'git' is consistently lowercased in
         compound terms elsewhere (e.g., 'git-opdragte', 'gitgids'). Use
         lowercase 'git se bou-opsies' for consistency.
       - suggest-msgstr: "sluit git se bou-opsies in"

  128. "index file corrupt"
       - score: 2
       - description: Inconsistent phrasing for 'index file corrupt': this
         entry uses the copula 'is korrup', while the related entry 'index file
         corrupt in repo %s' omits the copula ('indekslêer korrup in bewaarplek
         %s'). Use consistent phrasing.
       - suggest-msgstr: "indekslêer korrup"

  129. "invalid multi-pack-index chain: line '%s' not a hash"
       - score: 2
       - description: Terminology inconsistency: 'hash' is kept in English here
         ('is nie 'n hash nie'), but elsewhere it is translated as 'huts'
         (e.g., 'hutsweergawe', 'hutswaarde', 'hutsalgoritme'). Use
         'hutswaarde' or 'huts' consistently.
       - suggest-msgstr: "ongeldige multipakindeks-ketting: reël '%s' is nie 'n
         hutswaarde nie"

  130. "invalid trailer '%s': missing key before separator"
       - score: 2
       - description: Terminology inconsistency: 'trailer' is rendered as
         'sleepreël' here, but the dominant translation in this file is
         'aanhangsel' (e.g., 'aanhangsel-lêer', 'ongeldige aanhangsel'). Use
         'aanhangsel' consistently.
       - suggest-msgstr: "ongeldige aanhangsel '%s': sleutel ontbreek voor
         skeidingsteken"

  131. "it took %.2f seconds to check forced updates; you can
         use\\n'--no-show-forced-updates' or run 'git config
         fetch.showForcedUpdates false'\\nto avoid this check\\n"
       - score: 2
       - description: Register inconsistency: the translation uses the formal
         pronoun 'u' ('u kan'), but the rest of the file consistently addresses
         the user informally with 'jou'/'jy' (e.g., 'jy/jou' in help texts).
         Use 'jy' to match the dominant register.
       - suggest-msgstr: "dit het %.2f sekondes geneem om geforseerde
         bywerkings na te gaan; jy kan\\n'--no-show-forced-updates' gebruik of
         'git config fetch.showForcedUpdates false'\\nuitvoer om hierdie
         kontrole te vermy\\n"

  132. "just hash any random garbage to create corrupt objects for debugging
         Git"
       - score: 2
       - description: Capitalization and terminology inconsistency: 'Git' is
         capitalized here, but 'git' is consistently lowercased in compound
         terms elsewhere (e.g., 'git-opdragte', 'gitgids'). Also, the verb
         'hash' is kept in English while the noun is translated as 'huts'
         elsewhere. Use lowercase 'git' and consider 'huts' for consistency.
       - suggest-msgstr: "huts sommer enige ewekansige gemors om korrupte
         objekte te skep vir die ontfouting van git"

  133. "mtimes file %s has unsupported hash id %<PRIu32>"
       - score: 2
       - description: Terminology inconsistency: 'hash id' is kept in English
         as 'hash-id', but the noun 'hash' is translated as 'huts' throughout
         the file (e.g., 'hutswaarde', 'hutsalgoritme', 'hutsweergawe'). Use
         'huts-id' for consistency.
       - suggest-msgstr: "mtimes-lêer %s het nie-ondersteunde huts-id %<PRIu32>"

  134. "multi-pack-index hash version %u does not match version %u"
       - score: 2
       - description: Terminology inconsistency: 'hash version' is rendered as
         'hashweergawe' here, but the dominant Afrikaans term in this file is
         'hutsweergawe' (e.g., 'name-hash-version' -> 'naam-hutsweergawe',
         'commit-graph-hutsweergawe'). Use 'hutsweergawe' consistently.
       - suggest-msgstr: "multipakindeks-hutsweergawe %u stem nie ooreen met
         weergawe %u nie"

  135. "multi-pack-index reverse-index chunk is the wrong size"
       - score: 2
       - description: Terminology inconsistency: sibling multi-pack-index
         entries translate 'multi-pack-index' as 'multipakindeks' and 'chunk'
         as 'blok' (e.g., 'OID-opsoekblok', 'objekverplasingsblok',
         'paknaamblok'), but this entry keeps the English 'multi-pack-index'
         and uses 'stuk' instead of 'blok'. Use the established Afrikaans
         compound terms for consistency.
       - suggest-msgstr: "multipakindeks se omgekeerde-indeks-blok het die
         verkeerde grootte"

  136. "no threads support, ignoring --threads"
       - score: 2
       - description: Terminology inconsistency: the sibling message 'no
         threads support, ignoring %s' uses the singular compound
         'draadondersteuning', which matches the file's dominant pattern for
         'thread' compounds (e.g., 'draadpoel', 'draad skep',
         'lazy_dir-draad'). This entry uses the plural compound
         'drade-ondersteuning'. Use 'draadondersteuning' for consistency.
       - suggest-msgstr: "geen draadondersteuning nie, ignoreer --threads"

  137. "not removing '%s' recursively without -r"
       - score: 2
       - description: Voice inconsistency: the source uses the active
         participle 'not removing', and sibling messages such as 'not copying
         templates' and 'not deleting branch' use the active voice ('kopieer
         nie', 'skrap nie'), but this entry switches to the passive ('word ...
         verwyder'). Use the active voice for consistency.
       - suggest-msgstr: "verwyder nie '%s' rekursief sonder -r nie"

  138. "not setting branch '%s' as its own upstream"
       - score: 2
       - description: Voice inconsistency: the source uses the active
         participle 'not setting', and sibling messages 'not copying templates'
         and 'not deleting branch' use the active voice ('kopieer nie', 'skrap
         nie'), but this entry switches to the passive ('word ... gestel'). Use
         the active voice for consistency.
       - suggest-msgstr: "stel nie tak '%s' as sy eie stroomop nie"

  139. "override the up-to-date check"
       - score: 2
       - description: Terminology inconsistency: the verb 'override' is
         translated as 'ignoreer' here, but the same verb is consistently
         translated as 'oorskryf' in sibling messages (e.g., 'override author
         for commit', 'override date for commit', 'override the executable
         bit'). Use 'oorskryf' for consistency and to preserve the meaning of
         override.
       - suggest-msgstr: "oorskryf die bygewerktheidskontrole"

  140. "pack %s too large to consider in geometric progression"
       - score: 2
       - description: Terminology inconsistency and anglicism: 'geometric
         progression' is translated as 'geometriese progressie', but the
         standard Afrikaans term used elsewhere in this file is 'meetkundige
         reeks' (e.g., 'find a geometric sequence with factor <n>' -> 'vind 'n
         meetkundige reeks met faktor <N>'). Use 'meetkundige reeks' for
         consistency.
       - suggest-msgstr: "pak %s te groot om in meetkundige reeks te oorweeg"

  141. "prune locally removed refs"
       - score: 2
       - description: Terminology inconsistency: the verb 'prune' is
         consistently translated as 'snoei' throughout this file (e.g., 'prune
         loose refs' -> 'snoei los verwysings', 'prune unreferenced objects' ->
         'snoei onverwysde objekte', 'prune remote-tracking branches' -> 'snoei
         afgeleë volgtakke'), but this entry uses the phrasal verb 'sny ...
         weg'. Use 'snoei' for consistency.
       - suggest-msgstr: "snoei plaaslik verwyderde verwysings"

  142. "replaying merge commits is not supported yet!"
       - score: 2
       - description: Terminology inconsistency: 'replaying' is rendered as
         'herspeel' here, but the verb 'replay' is otherwise consistently
         rendered with 'oorspeel'/'oor speel' throughout the file (e.g., 'kon
         nie afstammelinge oorspeel nie', 'om oor te speel', 'speel oor op die
         gegewe vaslegging' in this same batch). Use 'oorspeel' for consistency.
       - suggest-msgstr: "oorspeel van saamsmeltvasleggings word nog nie
         ondersteun nie!"

  143. "require remote updates to be integrated locally"
       - score: 2
       - description: Terminology inconsistency: 'updates' is rendered as
         'opdaterings' here, but the dominant translation throughout the file
         is 'bywerkings' (e.g., 'geforseerde bywerking' for 'forced update',
         'verwysingsbywerking' for 'ref update', 'reflog-bywerking'). Use
         'bywerkings' for consistency.
       - suggest-msgstr: "vereis dat afgeleë bywerkings plaaslik geïntegreer
         word"

  144. "reset HEAD but keep local changes"
       - score: 2
       - description: Terminology inconsistency: 'local changes' is rendered as
         'plaaslike wysigings' here, but the dominant rendering in this file is
         'plaaslike veranderinge' (e.g., 'Jou plaaslike veranderinge aan die
         volgende lêers...', 'Geen plaaslike veranderinge om te stoor nie', and
         the sibling entry in this batch 'remove submodule working trees even
         if they contain local changes' -> 'plaaslike veranderinge'). Use
         'plaaslike veranderinge' for consistency.
       - suggest-msgstr: "stel HEAD terug maar behou plaaslike veranderinge"

  145. "reverse-index file %s has unsupported hash id %<PRIu32>"
       - score: 2
       - description: Terminology inconsistency: 'hash id' is kept in English
         as 'hash-id', but the noun 'hash' is translated as 'huts' throughout
         the file (e.g., 'hutswaarde', 'hutsalgoritme', 'hutsweergawe'). Use
         'huts-id' for consistency, matching the fix suggested for the sibling
         'mtimes file ... unsupported hash id' message.
       - suggest-msgstr: "omgekeerde-indekslêer %s het nie-ondersteunde huts-id
         %<PRIu32>"

  146. "revision"
       - score: 2
       - description: Terminology inconsistency: the glossary term 'revision'
         is rendered as 'revisie' here, but the adjacent glossary entry 'rev'
         uses 'hersiening', and 'hersiening' is the dominant rendering across
         the file (68 vs 23 lines; the '<rev>' placeholder likewise renders as
         '<hersiening>' on 21 lines vs '<revisie>' on 3). Use 'hersiening' so
         the glossary is internally consistent and follows the file's dominant
         terminology.
       - suggest-msgstr: "hersiening"

  147. "running trailer command '%s' failed"
       - score: 2
       - description: Terminology inconsistency: 'trailer' is rendered as
         'sleepreël' here, but the dominant translation in this file is
         'aanhangsel' (e.g., 'ongeldige aanhangsel', 'aanhangselwaardes', 'voer
         slegs die aanhangsels uit', and the sibling entry in this batch
         'reformat multiline trailer values' -> 'aanhangselwaardes'). Use
         'aanhangsel' consistently.
       - suggest-msgstr: "uitvoer van aanhangselopdrag '%s' het misluk"

  148. "search in index instead of in the work tree"
       - score: 2
       - description: Grammar: the article is missing in 'soek in indeks',
         while the same sentence uses the article in 'in die werkboom', and the
         file elsewhere consistently says 'in die indeks' (e.g., "pad '%s' is
         in die indeks"). Use 'soek in die indeks' for balanced, grammatical
         phrasing.
       - suggest-msgstr: "soek in die indeks in plaas van in die werkboom"

  149. "set up tracking mode (see git-branch(1))"
       - score: 2
       - description: Terminology inconsistency: 'tracking mode' is rendered as
         'naspoormodus' here, but branch tracking is otherwise consistently
         rendered with 'volg-' throughout the file ('afgeleë volgtak' for
         'remote-tracking branch', 'takvolgkonfigurasie' for 'branch tracking
         configuration', 'verstek-volgtak' for 'default tracking branch'). Use
         'volgmodus' for consistency.
       - suggest-msgstr: "stel volgmodus op (sien git-branch(1))"

  150. "show hash and subject, give twice for upstream branch"
       - score: 2
       - description: Terminology inconsistency: 'hash' is kept in English
         here, but the dominant translation throughout the file is 'huts'
         (e.g., 'hutswaarde', 'hutsalgoritme', 'hutsweergawe'; 18 occurrences
         of 'huts' vs a handful of leftover English 'hash' renderings). Use
         'huts' for consistency.
       - suggest-msgstr: "wys huts en onderwerp, gee twee keer vir stroomop-tak"

  151. "show original object ids of blobs/commits"
       - score: 2
       - description: Terminology inconsistency: 'object ID' is rendered with
         lowercase 'id' as 'objek-id's' here, but the dominant rendering in
         this file is capitalized 'objek-ID' (21 occurrences vs 4 lowercase,
         e.g., 'kort objek-ID %s is dubbelsinnig' in this same batch). Use
         'objek-ID's' for consistency.
       - suggest-msgstr: "wys oorspronklike objek-ID's van blobs/vasleggings"

  152. "show the config scope that defined each hook"
       - score: 2
       - description: Terminology inconsistency: 'config scope' is rendered as
         'konfigurasiebestek' here, but the sibling entry in this batch 'show
         scope of config (worktree, local, global, system, command)' uses
         'omvang van konfigurasie'. 'Omvang' is the established rendering for
         'scope' in this file; use it consistently.
       - suggest-msgstr: "wys die omvang van konfigurasie wat elke haak
         gedefinieer het"

  153. "some rev walking options will be overridden as '%s' bit in 'struct
         rev_info' will be forced"
       - score: 2
       - description: Terminology inconsistency: 'overridden' is rendered as
         'oorheers' here, but the dominant translation for 'override' in this
         file is 'oorskryf' (31 occurrences vs 11). Use 'oorskryf' for
         consistency.
       - suggest-msgstr: "sommige hersieningsdeurloop-opsies sal oorskryf word
         aangesien die '%s'-bis in 'struct rev_info' afgedwing sal word"

  154. "specifying branches to track makes sense only with fetch mirrors"
       - score: 2
       - description: Terminology inconsistency: 'to track' (branches) is
         rendered as 'om na te spoor' here, but branch tracking is otherwise
         consistently rendered with 'volg-' throughout the file ('afgeleë
         volgtak' for 'remote-tracking branch', 'takvolgkonfigurasie',
         'verstek-volgtak', and the 'volgmodus' fix suggested in the previous
         batch). Use 'volg' for consistency.
       - suggest-msgstr: "dit maak slegs sin om takke om te volg te spesifiseer
         met haal-spieëls"

  155. "src refspec %s does not match any"
       - score: 2
       - description: Grammar: the negation is incomplete — 'geen' requires the
         negative particle 'nie' at the end of the clause in Afrikaans ('geen
         ... nie'). 'pas by geen' should be 'pas by geen enkele nie' (or 'pas
         nie by enige nie').
       - suggest-msgstr: "bron-verwysingspesifikasie %s pas by geen enkele nie"

  156. "suboptimal pack - out of memory"
       - score: 2
       - description: Terminology inconsistency: 'out of memory' is rendered as
         the terse 'geheue op' here, but the established rendering in this file
         is 'geheue uitgeput' (memory exhausted, used in both other
         occurrences). Use 'geheue uitgeput' for consistency.
       - suggest-msgstr: "suboptimale pak - geheue uitgeput"

  157. "symlink '%s' exists, refusing to clone with --local"
       - score: 2
       - description: Terminology inconsistency: 'symlink' is rendered as the
         ad-hoc contraction 'simskakel' here, but the dominant rendering of the
         same concept in this file is the full 'simboliese skakel' (6
         occurrences vs 2). 'simskakel' is not an established Afrikaans term;
         use 'simboliese skakel' for consistency.
       - suggest-msgstr: "simboliese skakel '%s' bestaan, weier om met --local
         te kloon"

  158. "terminate entries with NUL byte"
       - score: 2
       - description: Terminology inconsistency: 'terminate' is rendered as
         'sluit ... af' here, but the sibling entries in this same batch
         consistently use 'beëindig' ('beëindig inskrywings met NUL', 'beëindig
         invoer- en afvoerlêers met 'n NUL-karakter', 'beëindig rekords met 'n
         NUL-karakter', 'beëindig waardes met NUL-greep'). Use 'beëindig' for
         consistency.
       - suggest-msgstr: "beëindig inskrywings met NUL-greep"

  159. "terminate input and output records by a NUL character"
       - score: 2
       - description: Terminology inconsistency: 'output' is rendered as
         'uitvoer-' here ('uitvoerrekords'), but the dominant rendering
         throughout the file is 'afvoer' (e.g., 'standaardafvoer',
         'afvoerlêers', 'verskilafvoer', and the direct sibling 'beëindig
         invoer- en afvoerlêers met 'n NUL-karakter'). Use 'afvoerrekords' for
         consistency.
       - suggest-msgstr: "beëindig invoer- en afvoerrekords met 'n NUL-karakter"

  160. "terminating chunk id appears earlier than expected"
       - score: 2
       - description: Terminology inconsistency: 'chunk' is rendered as 'stuk'
         here, but the dominant rendering in this file is 'blok' (20
         occurrences, e.g., 'OID-opsoekblok', 'vasleggingsdatablok',
         'multipakindeks se vereiste paknaamblok' vs 6 'stuk'). Use 'blok-id'
         for consistency, matching the fix suggested for 'multi-pack-index
         reverse-index chunk is the wrong size'.
       - suggest-msgstr: "beëindigende blok-id verskyn vroeër as verwag"

  161. "too large to be a .git file: '%s'"
       - score: 2
       - description: Grammar: '.git file' is rendered with inverted word order
         as 'lêer .git' ('file .git'), which is not a valid Afrikaans noun
         phrase; it should be the compound '.git-lêer'. Note this inverted
         pattern is systematic throughout the file (about 7 occurrences, e.g.
         "is nie 'n lêer .git nie", "lêer .git is stukkend", "lêer .git se
         absolute/relatiewe pad"), all of which should read '.git-lêer'.
       - suggest-msgstr: "te groot om 'n .git-lêer te wees: '%s'"

  162. "trailers file contains empty line"
       - score: 2
       - description: Terminology inconsistency: 'trailer' is rendered as
         'sleepreël' here, but the dominant rendering throughout the file is
         'aanhangsel' (12 occurrences, e.g. the sibling entries in this batch
         'trailer' -> 'aanhangsel' and 'trailer(s) to add' -> 'aanhangsel(s) om
         by te voeg', plus 'snoei leë aanhangsels', 'waar om die nuwe
         aanhangsel te plaas'). Use 'aanhangsellêer' for consistency (also
         applies to the 'Signed-off-by-sleepreël' renderings elsewhere).
       - suggest-msgstr: "aanhangsellêer bevat leë reël"

  163. "trailers file is empty"
       - score: 2
       - description: Terminology inconsistency: 'trailer' is rendered as
         'sleepreël' here, but the dominant rendering throughout the file is
         'aanhangsel' (12 occurrences; see the sibling entry 'trailers file
         contains empty line' in this batch). Use 'aanhangsellêer' for
         consistency.
       - suggest-msgstr: "aanhangsellêer is leeg"

  164. "unable to add '%s' to index"
       - score: 2
       - description: Grammar: the definite article is missing — 'by indeks
         voeg' should be 'by die indeks voeg'. The article is used consistently
         elsewhere in the file ('in die indeks', 'by die indeks gevoeg is',
         'werk stat-inligting in die indekslêer by'); the same omission was
         flagged before in 'soek in indeks in plaas van in die werkboom'.
       - suggest-msgstr: "kan nie '%s' by die indeks voeg nie"

  165. "unable to create diagnostics archive %s"
       - score: 2
       - description: Terminology inconsistency: 'diagnostics archive' is
         rendered as the compound 'diagnostiekargief' here, but the established
         rendering in the sibling entries (previous batch) is the adjective
         phrase 'diagnostiese argief' ('spesifiseer 'n bestemming vir die
         diagnostiese argief', 'spesifiseer die inhoud van die diagnostiese
         argief'). Use 'diagnostiese argief' for consistency.
       - suggest-msgstr: "kan nie diagnostiese argief %s skep nie"

  166. "unable to create threaded lstat: %s"
       - score: 2
       - description: Word formation: 'gedrade' is not an established Afrikaans
         word — it is an ad hoc past-participle-style coinage from 'draad'
         (thread) that a native reader cannot parse. Render 'threaded'
         descriptively instead, following the '-gebaseerde' pattern already
         used in the file ('Padgebaseerde delta-kompressie gebruik tot %d
         draad').
       - suggest-msgstr: "kan nie draadgebaseerde lstat skep nie: %s"

  167. "unable to deflate appended object (%d)"
       - score: 2
       - description: Terminology inconsistency and semantic error: 'deflate'
         (zlib compression) is rendered as 'ontspan' here, which means
         'relax/decompress' — the opposite of the intended meaning. The
         established rendering in this file is 'saampers' (4 occurrences, e.g.
         the direct sibling in this batch 'kan nie nuwe objek %s saampers nie
         (%d)', plus 'kan nie versoek saampers nie; zlib deflate-fout %d'). Use
         'saampers' for consistency and correctness.
       - suggest-msgstr: "kan nie aangehegte objek saampers nie (%d)"

  168. "unable to load rev-index for pack '%s'"
       - score: 2
       - description: Terminology inconsistency: 'rev-index' (the pack reverse
         index) is kept in English here, but the same concept is otherwise
         consistently rendered as 'omgekeerde indeks'/'omgekeerde-indeks' in
         this file (9 occurrences, e.g. 'kan nie omgekeerde indekslêer stoor
         nie', 'kon nie omgekeerde indeks vir MIDX %s laai nie',
         'omgekeerde-indekslêer %s is te klein'). Use 'omgekeerde indeks' for
         consistency (the 3 leftover English 'rev-index' renderings, including
         this one, should be aligned).
       - suggest-msgstr: "kan nie omgekeerde indeks vir pak '%s' laai nie"

  169. "unable to locate repository; .git file broken"
       - score: 2
       - description: Grammar: '.git file' is rendered with inverted word order
         as 'lêer .git' ('file .git'), which is not a valid Afrikaans noun
         phrase; it should be '.git-lêer' (compare the correctly ordered
         sibling in this batch: '.git is nie 'n lêer nie'). This is part of the
         systematic inverted pattern flagged in the previous batch (about 7
         occurrences throughout the file).
       - suggest-msgstr: "kan nie bewaarplek vind nie; .git-lêer is stukkend"

  170. "unable to locate repository; .git file does not reference a repository"
       - score: 2
       - description: Grammar: '.git file' is rendered with inverted word order
         as 'lêer .git' ('file .git'); it should be '.git-lêer'. Same
         systematic pattern as the previous batch (about 7 occurrences
         throughout the file).
       - suggest-msgstr: "kan nie bewaarplek vind nie; .git-lêer verwys nie na
         'n bewaarplek nie"

  171. "unable to parse --pretty format"
       - score: 2
       - description: Grammar: '--pretty format' is rendered with inverted word
         order as 'formaat --pretty' ('format --pretty'), which is not a valid
         Afrikaans noun phrase; it should be the compound '--pretty-formaat',
         following the pattern used elsewhere (e.g. '%s-kopstuk' for '%s
         header', 'strftime-formaatagtervoegsel' for 'strftime format suffix').
       - suggest-msgstr: "kan nie --pretty-formaat ontleed nie"

  172. "unable to parse object header of %s"
       - score: 2
       - description: Terminology inconsistency: 'header' is rendered as
         'objekkopskrif' here, but the dominant rendering throughout the file
         is 'kopstuk' (12+ occurrences, e.g. the direct sibling in this batch
         'kan nie kopstuk van %s ontleed nie' for 'unable to parse header of
         %s', plus 'kan nie %s-kopstuk ontleed nie', 'kan nie kopstuk lees
         nie', 'kon nie brokkopstuk ontleed nie'). Note: 'write_reuse_object:
         kan nie objekkopskrif van %s ontleed nie' elsewhere has the same
         issue. Use 'objekkopstuk' for consistency.
       - suggest-msgstr: "kan nie objekkopstuk van %s ontleed nie"

  173. "unable to parse object id: %s"
       - score: 2
       - description: Terminology inconsistency: 'object id' is rendered with
         lowercase 'id' as 'objek-id' here, but the dominant rendering in this
         file is capitalized 'objek-ID' (21 occurrences vs 4 lowercase, e.g.
         'onverwagte nie-heksadesimale objek-ID' in this same batch). Use
         'objek-ID' for consistency.
       - suggest-msgstr: "kan nie objek-ID ontleed nie: %s"

  174. "unable to parse sparse filter data in '%s'"
       - score: 2
       - description: Terminology inconsistency: 'sparse filter data' is
         rendered as the hyphenated compound 'yl-filterdata' here, but the
         direct sibling entry in this batch ('unable to parse sparse filter
         data in %s', differing only in quoting) uses 'yl filterdata'. The
         file's established pattern keeps 'sparse X' (space-separated) as 'yl
         X' ('yl indeks', 'yl inskrywings', 'yl gidse', 'yl
         bereikbaarheidsalgoritme'), reserving the hyphen for 'sparse-checkout'
         -> 'yl-uitcheck'. Use 'yl filterdata' for consistency.
       - suggest-msgstr: "kan nie yl filterdata in '%s' ontleed nie"

  175. "unable to remove %s from index"
       - score: 2
       - description: Grammar: the definite article is missing — 'uit indeks
         verwyder' should be 'uit die indeks verwyder' (compare 'daar uit die
         indeks uitgecheck word'). The article is the established pattern with
         other prepositions ('in die indeks', 11 occurrences); the same
         omission was flagged before in 'soek in indeks' and 'kan nie '%s' by
         indeks voeg nie'.
       - suggest-msgstr: "kan nie %s uit die indeks verwyder nie"

  176. "unable to update %s"
       - score: 2
       - description: Terminology inconsistency: the verb 'update' is rendered
         as 'opdateer' here, but the dominant rendering throughout the file is
         'bywerk' (16+ occurrences, e.g. the sibling entries in this batch 'kan
         nie kasboom bywerk nie', 'kan nie plaaslike verwysing bywerk nie',
         'kan nie tydelike indeks bywerk nie', 'kan nie URL-basis vanaf
         herleiding bywerk nie', plus 'kon nie konfigurasielêer bywerk nie',
         'kon nie verwysings bywerk nie'). Use 'bywerk' for consistency.
       - suggest-msgstr: "kan nie %s bywerk nie"

  177. "unable to update HEAD"
       - score: 2
       - description: Terminology inconsistency: the verb 'update' is rendered
         as 'opdateer' here, but the dominant rendering throughout the file is
         'bywerk' (16+ occurrences; see the sibling entry 'unable to update %s'
         in this batch). Use 'bywerk' for consistency.
       - suggest-msgstr: "kan nie HEAD bywerk nie"

  178. "unexpected MIDX output: '%s'"
       - score: 2
       - description: Terminology inconsistency: 'output' (noun) is rendered as
         'uitvoer' here, but in this file 'uitvoer' is used for the verb
         'execute/perform' ('kon nie '%s' uitvoer nie', 'Kon nie
         drierigting-saamsmelting uitvoer nie'), while the established
         rendering for 'output' is 'afvoer' ('deaktiveer die afvoer wat deur
         --stats gewys word', 'kon nie helper se afvoer-fd dupliseer nie',
         'invoer- en afvoerreëls'). Use 'MIDX-afvoer' for consistency.
       - suggest-msgstr: "onverwagte MIDX-afvoer: '%s'"

  179. "unexpected flush packet while reading remote unpack status"
       - score: 2
       - description: Terminology inconsistency: 'flush packet' is rendered as
         the solid compound 'spoelpakkie' here, but the dominant rendering is
         the hyphenated 'spoel-pakkie' (3 occurrences: 'kan nie spoel-pakkie
         skryf nie' and 'skryf van spoel-pakkie het misluk' in this same batch,
         plus 'diens verwag, maar spoel-pakkie gekry'; compare also
         'skeidings-pakkie' and 'reaksie-einde-pakkie'). Use 'spoel-pakkie' for
         consistency.
       - suggest-msgstr: "onverwagte spoel-pakkie tydens lees van afgeleë
         uitpakstatus"

  180. "unhandled case in 'has_worktree_moved': %d"
       - score: 2
       - description: Terminology inconsistency: 'unhandled' is rendered as
         'onbehandelde' here, but the dominant rendering in this file is
         'onhanteerde' (the sibling entry in this batch 'unhandled object '%s'
         given.' -> 'onhanteerde objek', plus 'onhanteerde branch.%s.rebase=%s'
         and 'make_script: onhanteerde opsies'). Use 'onhanteerde' for
         consistency.
       - suggest-msgstr: "onhanteerde geval in 'has_worktree_moved': %d"

  181. "unknown --date-format argument %s"
       - score: 2
       - description: Terminology inconsistency: '--date-format argument' is
         rendered with inverted word order as 'argument ----date-format', but
         the dominant pattern in this file is the compound '--X-argument' (16
         occurrences, e.g. '%(trailers)-argument', 'last-modified-argument',
         'padspesifikasie-argument', 'untracked-files-argument'). Use
         '--date-format-argument' for consistency (the inverted pattern also
         appears elsewhere: 'argument --color-moved', 'argument --word-diff',
         'argument --ancestry-path', 'argument --ignore-submodules', 'argument
         --trailer', which should likewise be aligned).
       - suggest-msgstr: "onbekende --date-format-argument %s"

  182. "unknown --mirror argument: %s"
       - score: 2
       - description: Terminology inconsistency: '--mirror argument' is
         rendered with inverted word order as 'argument ----mirror', but the
         dominant pattern in this file is the compound '--X-argument' (16
         occurrences, e.g. '%(trailers)-argument', 'last-modified-argument',
         'padspesifikasie-argument', 'untracked-files-argument'). Use
         '--mirror-argument' for consistency (the inverted pattern also appears
         elsewhere: 'argument --color-moved', 'argument --word-diff', 'argument
         --ancestry-path', 'argument --ignore-submodules', 'argument
         --trailer', which should likewise be aligned).
       - suggest-msgstr: "onbekende --mirror-argument: %s"

  183. "unknown --signed-commits mode '%s'"
       - score: 2
       - description: Terminology inconsistency: '--signed-commits mode' is
         rendered with inverted word order as 'modus --signed-commits', but the
         dominant pattern in this file is the compound 'X-modus' (e.g.
         '%s-modus', 'color-moved-ws-modus', 'tag-of-filtered-modus',
         'herkoderingsmodus' in this same batch). Use '--signed-commits-modus'
         for consistency.
       - suggest-msgstr: "onbekende --signed-commits-modus '%s'"

  184. "unknown --signed-tags mode '%s'"
       - score: 2
       - description: Terminology inconsistency: '--signed-tags mode' is
         rendered with inverted word order as 'modus --signed-tags', but the
         dominant pattern in this file is the compound 'X-modus' (see the
         sibling entry 'unknown --signed-commits mode' in this batch). Use
         '--signed-tags-modus' for consistency.
       - suggest-msgstr: "onbekende --signed-tags-modus '%s'"

  185. "unknown diff status: %c"
       - score: 2
       - description: Terminology inconsistency: 'diff' is kept in English as
         'diff-status' here, but the dominant rendering of 'diff' throughout
         the file is 'verskil' ('kan nie verskil vir '%s' genereer nie',
         'onverwagte verskilstatus %c' — the same 'diff status' concept
         rendered as 'verskilstatus' elsewhere). Use 'verskilstatus' for
         consistency.
       - suggest-msgstr: "onbekende verskilstatus: %c"

  186. "unknown hash algorithm '%s'"
       - score: 2
       - description: Terminology inconsistency: 'hash' is kept in English as
         'hash-algoritme' here, but the dominant rendering is 'hutsalgoritme'
         (9 occurrences, e.g. the sibling entry in this batch 'onbekende
         Git-hutsalgoritme in gpgsig' for 'unknown git hash algorithm in
         gpgsig', plus 'spesifiseer die hutsalgoritme om te gebruik'). Use
         'hutsalgoritme' for consistency.
       - suggest-msgstr: "onbekende hutsalgoritme '%s'"

  187. "unknown ref storage format '%s'"
       - score: 2
       - description: Terminology inconsistency: 'ref storage format' is
         rendered as 'verwysingstoorformaat' here, but the sibling entry in
         this batch 'unknown ref storage format: '%s'' (differing only in
         punctuation) uses 'verwysingsbergingsformaat', which is also used
         elsewhere ('verwysingsbergingsformaat' in the repository-format
         check). 'Bergingsformaat' is the established rendering for 'storage
         format'; use 'verwysingsbergingsformaat' for consistency.
       - suggest-msgstr: "onbekende verwysingsbergingsformaat '%s'"

  188. "unordered stage entries in index"
       - score: 2
       - description: Grammar: the definite article is missing — 'in indeks'
         should be 'in die indeks'. The article is the established pattern ('in
         die indeks', 11 occurrences, e.g. 'Gids %s is in die indeks',
         'bestemming bestaan in die indeks'); the same omission was flagged
         before in 'soek in indeks in plaas van in die werkboom' and 'kan nie
         '%s' by indeks voeg nie'.
       - suggest-msgstr: "ongeordende stadium-inskrywings in die indeks"

  189. "unrecognized '--empty=' action '%s'; valid values are \\\"drop\\\",
         \\\"keep\\\", and \\\"abort\\\"."
       - score: 2
       - description: Terminology inconsistency: 'unrecognized' is rendered as
         'onbekende' here, but the dominant rendering for 'unrecognized' in
         this file is 'onherkende' (21 occurrences, e.g. the sibling entries in
         this batch 'onherkende argument --schedule', 'onherkende binêre lap',
         'onherkende kleur', 'onherkende opsie'). 'Onbekende' is the rendering
         for 'unknown'; keeping the two distinct avoids ambiguity. Use
         'onherkende' for consistency.
       - suggest-msgstr: "onherkende '--empty='-aksie '%s'; geldige waardes is
         \\\"drop\\\", \\\"keep\\\" en \\\"abort\\\"."

  190. "unrecognized --schedule argument '%s'"
       - score: 2
       - description: Terminology inconsistency: '--schedule argument' is
         rendered with inverted word order as 'argument ----schedule', but the
         dominant pattern in this file is the compound '--X-argument' (16
         occurrences, e.g. '%(trailers)-argument', 'last-modified-argument',
         'padspesifikasie-argument', 'untracked-files-argument'). Use
         '--schedule-argument' for consistency (the inverted pattern also
         appears elsewhere: 'argument --color-moved', 'argument --word-diff',
         'argument --ancestry-path', 'argument --ignore-submodules', 'argument
         --trailer', which should likewise be aligned).
       - suggest-msgstr: "onherkende --schedule-argument '%s'"

  191. "unrecognized --scheduler argument '%s'"
       - score: 2
       - description: Terminology inconsistency: '--scheduler argument' is
         rendered with inverted word order as 'argument ----scheduler', but the
         dominant pattern in this file is the compound '--X-argument' (16
         occurrences, e.g. '%(trailers)-argument', 'last-modified-argument',
         'padspesifikasie-argument', 'untracked-files-argument'). Use
         '--scheduler-argument' for consistency (the inverted pattern also
         appears elsewhere: 'argument --color-moved', 'argument --word-diff',
         'argument --ancestry-path', 'argument --ignore-submodules', 'argument
         --trailer', which should likewise be aligned).
       - suggest-msgstr: "onherkende --scheduler-argument '%s'"

  192. "unrecognized --split argument, %s"
       - score: 2
       - description: Terminology inconsistency: '--split argument' is rendered
         with inverted word order as 'argument ----split', but the dominant
         pattern in this file is the compound '--X-argument' (16 occurrences,
         e.g. '%(trailers)-argument', 'last-modified-argument',
         'padspesifikasie-argument', 'untracked-files-argument'). Use
         '--split-argument' for consistency (the inverted pattern also appears
         elsewhere: 'argument --color-moved', 'argument --word-diff', 'argument
         --ancestry-path', 'argument --ignore-submodules', 'argument
         --trailer', which should likewise be aligned).
       - suggest-msgstr: "onherkende --split-argument, %s"

  193. "unrecognized --type argument, %s"
       - score: 2
       - description: Terminology inconsistency: '--type argument' is rendered
         with inverted word order as 'argument ----type', but the dominant
         pattern in this file is the compound '--X-argument' (16 occurrences,
         e.g. '%(trailers)-argument', 'last-modified-argument',
         'padspesifikasie-argument', 'untracked-files-argument'). Use
         '--type-argument' for consistency (the inverted pattern also appears
         elsewhere: 'argument --color-moved', 'argument --word-diff', 'argument
         --ancestry-path', 'argument --ignore-submodules', 'argument
         --trailer', which should likewise be aligned).
       - suggest-msgstr: "onherkende --type-argument, %s"

  194. "unrecognized bundle hash algorithm: %s"
       - score: 2
       - description: Terminology inconsistency: 'unrecognized' is rendered as
         'onbekende' here, but the dominant rendering for 'unrecognized' in
         this file is 'onherkende' (21 occurrences; see the sibling entries in
         this batch). Use 'onherkende' for consistency.
       - suggest-msgstr: "onherkende bondel-hutsalgoritme: %s"

  195. "unrecognized bundle mode from URI '%s'"
       - score: 2
       - description: Terminology inconsistency: 'unrecognized' is rendered as
         'onbekende' here, but the dominant rendering for 'unrecognized' in
         this file is 'onherkende' (21 occurrences; see the sibling entries in
         this batch). Use 'onherkende' for consistency.
       - suggest-msgstr: "onherkende bondelmodus vanaf URI '%s'"

  196. "unrecognized header: %s%s (%d)"
       - score: 2
       - description: Terminology inconsistency (double): (1) 'unrecognized' is
         rendered as 'onbekende' but the established rendering is 'onherkende'
         (21 occurrences, e.g. 'onherkende argument: %s', 'onherkende opsie:
         '%s'' in this batch); (2) 'header' is rendered as 'kopskrif' but the
         dominant rendering throughout the file is 'kopstuk' (12+ occurrences,
         e.g. 'kan nie kopstuk lees nie', 'kon nie brokkopstuk ontleed nie').
         Use 'onherkende kopstuk' for consistency.
       - suggest-msgstr: "onherkende kopstuk: %s%s (%d)"

  197. "unset the upstream info"
       - score: 2
       - description: Terminology inconsistency: 'unset' is rendered as
         'verwyder' here, but the established rendering for 'unset' in this
         file is 'ontstel' (10 occurrences, e.g. the sibling entries in this
         batch 'ontstel alle meerwaardige konfigurasie-opsies' and 'ontstel
         meerwaardige konfigurasie-opsies met passende waardes', plus 'te veel
         argumente om stroomop te ontstel'). Use 'ontstel' for consistency.
       - suggest-msgstr: "ontstel die stroomop-inligting"

  198. "update ignored files (default)"
       - score: 2
       - description: Terminology inconsistency: the verb 'update' is rendered
         as 'dateer ... op' here (the separable form of 'opdateer'), but the
         dominant rendering throughout the file is 'bywerk' (16+ occurrences,
         e.g. the sibling entries in this batch 'werk nagespoorde lêers by',
         'werk werkboom by met saamsmeltresultaat', 'werk die indeks by met
         hergebruikte konflikoplossing'). Use 'werk geïgnoreerde lêers by' for
         consistency.
       - suggest-msgstr: "werk geïgnoreerde lêers by (verstek)"

  199. "update-ref requires a fully qualified refname e.g. refs/heads/%s"
       - score: 2
       - description: Grammar: the compound 'verwysingnaam' is missing the
         linking 's' — Afrikaans compounds of nouns ending in '-ing' take a
         linking 's' ('verwysingsnaam'), and that is the dominant form in this
         file (17 occurrences, e.g. the sibling entry in this batch 'werk
         <verwysingsnaam> by', plus 'ongeldige verwysingsnaam: %s', 'Verwag 'n
         volledige verwysingsnaam'). Note: 'slegte vervangingsverwysingnaam'
         and 'is nie 'n geldige verwysingnaam nie' elsewhere have the same
         issue. Use 'verwysingsnaam' for consistency.
       - suggest-msgstr: "update-ref vereis 'n volledig gekwalifiseerde
         verwysingsnaam, bv. refs/heads/%s"

  200. "use a bitmap index if available to speed up counting objects"
       - score: 2
       - description: Terminology inconsistency: 'bitmap index' is rendered as
         the solid compound 'bitmapindeks' here, but the dominant rendering is
         the hyphenated 'bitmap-indeks' (7 occurrences, e.g. the sibling entry
         in this batch 'nie-ondersteunde weergawe '%d' vir bitmap-indekslêer',
         plus 'skryf bitmap-indeks', 'korrupte bitmap-indeks (te klein)', 'kon
         nie bitmap-indeks laai nie'). Use 'bitmap-indeks' for consistency.
       - suggest-msgstr: "gebruik 'n bitmap-indeks indien beskikbaar om die tel
         van objekte te versnel"

  201. "use mail map file"
       - score: 2
       - description: Misleading translation: 'mail map file' is decomposed
         into 'e-poskaartlêer', which literally means 'e-card/postcard file' in
         Afrikaans ('e-poskaart' = e-card), not a mail map. Everywhere else in
         this file 'mailmap' is kept in English ('mailmap: ongeldige Booleaanse
         waarde', 'lees bykomende mailmap-inskrywings vanaf lêer', 'git
         check-mailmap'). Use 'gebruik mailmap-lêer' for consistency and to
         avoid the postcard misreading.
       - suggest-msgstr: "gebruik mailmap-lêer"

  202. "use the specified name-hash function to group similar objects"
       - score: 2
       - description: Terminology inconsistency: 'hash' is kept in English in
         the half-translated compound 'naam-hash-funksie' ('name' is translated
         but 'hash' is not), but the dominant rendering of 'hash' in this file
         is 'huts' (hutsalgoritme, 9 occurrences, e.g. the sibling entry
         'onbekende Git-hutsalgoritme in gpgsig', plus 'spesifiseer die
         hutsalgoritme om te gebruik'; a previous batch already flagged
         'hash-algoritme'). Use 'naam-huts-funksie' for a fully consistent
         compound.
       - suggest-msgstr: "gebruik die gespesifiseerde naam-huts-funksie om
         soortgelyke objekte te groepeer"

  203. "using multiple --group options with stdin is not supported"
       - score: 2
       - description: Terminology inconsistency: '--group options' is rendered
         with inverted word order as 'opsies --group', but the dominant pattern
         in this file is the compound 'X-opsies' (23 occurrences, e.g.
         'konfigurasie-opsies', 'naamkonfigurasie-opsies', 'meerwaardige
         konfigurasie-opsies'). This mirrors the 'argument --X' inversions
         flagged in a previous batch. Use '--group-opsies' for consistency (the
         inverted pattern also appears outside this batch in 'ongeldige opsie
         --name-hash-version: %d', which should likewise read
         '--name-hash-version-opsie' or similar).
       - suggest-msgstr: "die gebruik van veelvuldige --group-opsies met stdin
         word nie ondersteun nie"

  204. "view diff between HEAD and index"
       - score: 2
       - description: Grammar: the definite article is missing — 'tussen HEAD
         en indeks' should be 'tussen HEAD en die indeks'. While 'HEAD' is a
         proper noun needing no article, 'indeks' is a common noun and takes
         'die'; the article is the established pattern ('die indeks' after
         prepositions, 47 occurrences, e.g. 'Gids %s is in die indeks',
         'bestemming bestaan in die indeks', 'uit die indeks en werkboom').
       - suggest-msgstr: "bekyk verskil tussen HEAD en die indeks"

  205. "will not add file alias '%s' ('%s' already exists in index)"
       - score: 2
       - description: Grammar: the definite article is missing — 'bestaan reeds
         in indeks' should be 'bestaan reeds in die indeks'. The article is the
         established pattern ('die indeks' after prepositions, 47 occurrences;
         the same omission was flagged before in 'soek in indeks in plaas van
         in die werkboom' and 'kan nie '%s' by indeks voeg nie'). Note: '%s:
         already exists in index' elsewhere has the same issue.
       - suggest-msgstr: "sal nie lêeralias '%s' byvoeg nie ('%s' bestaan reeds
         in die indeks)"

  206. "write a bitmap index if possible"
       - score: 2
       - description: Terminology inconsistency: 'bitmap index' is rendered as
         the solid compound 'bitmapindeks' here, but the dominant rendering is
         the hyphenated 'bitmap-indeks' (11 occurrences, e.g. the sibling entry
         in this batch 'write bitmap index' -> 'skryf bitmap-indeks', plus
         'korrupte bitmap-indeks (te klein)', 'kon nie bitmap-indeks laai
         nie'). The same issue was flagged in a previous batch and also appears
         outside this batch in 'failed to write bitmap index' -> 'kon nie
         bitmapindeks skryf nie'. Use 'bitmap-indeks' for consistency.
       - suggest-msgstr: "skryf 'n bitmap-indeks indien moontlik"

  207. "write a bitmap index together with the pack index"
       - score: 2
       - description: Terminology inconsistency: 'bitmap index' is rendered as
         the solid compound 'bitmapindeks' here, but the dominant rendering is
         the hyphenated 'bitmap-indeks' (11 occurrences, e.g. the sibling entry
         in this batch 'write bitmap index' -> 'skryf bitmap-indeks', plus
         'korrupte bitmap-indeks (te klein)', 'kon nie bitmap-indeks laai
         nie'). The same issue was flagged in a previous batch and also appears
         outside this batch in 'failed to write bitmap index' -> 'kon nie
         bitmapindeks skryf nie'. Use 'bitmap-indeks' for consistency.
       - suggest-msgstr: "skryf 'n bitmap-indeks saam met die pakindeks"

  208. "write some responses to <fd> instead of stdout"
       - score: 2
       - description: Placeholder error: the '<fd>' placeholder (a POSIX file
         descriptor, the standard abbreviation) is rendered as '<lb>', which is
         not a recognizable abbreviation in Afrikaans or English and gives the
         reader no way to know what to pass. Unlike full-word placeholders that
         are translated in this file ('<file>' -> '<lêer>', '<notes-ref>' ->
         '<notasverwysing>'), 'fd' is an abbreviation and should be kept as is.
       - suggest-msgstr: "skryf sommige antwoorde na <fd> in plaas van stdout"

  209. "write the commit-graph after fetching"
       - score: 2
       - description: Ambiguity: 'after fetching' is rendered as 'na haal', but
         'skryf ... na ...' is the established pattern for 'write ... to ...'
         in this file (e.g. 'skryf die argief na hierdie lêer', 'skryf gehaalde
         verwysings na die FETCH_HEAD-lêer', 'skryf sommige antwoorde na
         <fd>'), so 'skryf die vasleggingsgrafiek na haal' is most naturally
         misread as writing *to* 'haal'. Use 'nadat gehaal is' to make the
         temporal meaning unambiguous. Note: the same 'na haal' pattern appears
         in 'voer maintenance --auto uit na haal' and 'snoei afgeleës na haal'
         (less ambiguous, but worth aligning).
       - suggest-msgstr: "skryf die vasleggingsgrafiek nadat gehaal is"

  210. "write_reuse_object: unable to parse object header of %s"
       - score: 2
       - description: Terminology inconsistency: 'header' is rendered as
         'kopskrif' in 'objekkopskrif' here, but the dominant rendering
         throughout the file is 'kopstuk' (12+ occurrences, e.g. 'kon nie
         brokkopstuk ontleed nie', 'kopstuk van git diff kort
         lêernaaminligting', 'verkeerde kopstuk'). The same 'objekkopskrif'
         issue was flagged in a previous batch (the parallel entry 'kan nie
         objekkopskrif van %s ontleed nie' elsewhere has it too). Use
         'objekkopstuk' for consistency.
       - suggest-msgstr: "write_reuse_object: kan nie objekkopstuk van %s
         ontleed nie"

  211. "y - apply this hunk to index and worktree\\nn - do not apply this hunk
         to index and worktree\\nq - quit; do not apply this hunk or any of the
         remaining ones\\na - apply this hunk and all later hunks in the
         file\\nd - do not apply this hunk or any of the later hunks in the
         file\\n"
       - score: 2
       - description: Grammar: the definite article is missing after the
         preposition — bare singular 'indeks'/'werkboom' should take 'die' ('op
         die indeks', 'uit die indeks en werkboom'). The article is the
         established pattern ('die indeks' after prepositions, 47 occurrences,
         e.g. 'Gids %s is in die indeks'); the same omission recurs in the
         other y/n/q/a/d help texts in this batch and in the add-patch prompts
         ('Verwerp modusverandering uit indeks en werkboom').
       - suggest-msgstr: "y - pas hierdie brok op die indeks en werkboom
         toe\\nn - moenie hierdie brok op die indeks en werkboom toepas nie\\nq
         - verlaat; moenie hierdie brok of enige van die oorblywendes toepas
         nie\\na - pas hierdie brok en alle latere brokke in die lêer toe\\nd -
         moenie hierdie brok of enige van die latere brokke in die lêer toepas
         nie\\n"

  212. "y - apply this hunk to index\\nn - do not apply this hunk to index\\nq
         - quit; do not apply this hunk or any of the remaining ones\\na -
         apply this hunk and all later hunks in the file\\nd - do not apply
         this hunk or any of the later hunks in the file\\n"
       - score: 2
       - description: Grammar: the definite article is missing after the
         preposition — bare singular 'indeks'/'werkboom' should take 'die' ('op
         die indeks', 'uit die indeks en werkboom'). The article is the
         established pattern ('die indeks' after prepositions, 47 occurrences,
         e.g. 'Gids %s is in die indeks'); the same omission recurs in the
         other y/n/q/a/d help texts in this batch and in the add-patch prompts
         ('Verwerp modusverandering uit indeks en werkboom').
       - suggest-msgstr: "y - pas hierdie brok op die indeks toe\\nn - moenie
         hierdie brok op die indeks toepas nie\\nq - verlaat; moenie hierdie
         brok of enige van die oorblywendes toepas nie\\na - pas hierdie brok
         en alle latere brokke in die lêer toe\\nd - moenie hierdie brok of
         enige van die latere brokke in die lêer toepas nie\\n"

  213. "y - apply this hunk to worktree\\nn - do not apply this hunk to
         worktree\\nq - quit; do not apply this hunk or any of the remaining
         ones\\na - apply this hunk and all later hunks in the file\\nd - do
         not apply this hunk or any of the later hunks in the file\\n"
       - score: 2
       - description: Grammar: the definite article is missing after the
         preposition — bare singular 'indeks'/'werkboom' should take 'die' ('op
         die indeks', 'uit die indeks en werkboom'). The article is the
         established pattern ('die indeks' after prepositions, 47 occurrences,
         e.g. 'Gids %s is in die indeks'); the same omission recurs in the
         other y/n/q/a/d help texts in this batch and in the add-patch prompts
         ('Verwerp modusverandering uit indeks en werkboom').
       - suggest-msgstr: "y - pas hierdie brok op die werkboom toe\\nn - moenie
         hierdie brok op die werkboom toepas nie\\nq - verlaat; moenie hierdie
         brok of enige van die oorblywendes toepas nie\\na - pas hierdie brok
         en alle latere brokke in die lêer toe\\nd - moenie hierdie brok of
         enige van die latere brokke in die lêer toepas nie\\n"

  214. "y - discard this hunk from index and worktree\\nn - do not discard this
         hunk from index and worktree\\nq - quit; do not discard this hunk or
         any of the remaining ones\\na - discard this hunk and all later hunks
         in the file\\nd - do not discard this hunk or any of the later hunks
         in the file\\n"
       - score: 2
       - description: Grammar: the definite article is missing after the
         preposition — bare singular 'indeks'/'werkboom' should take 'die' ('op
         die indeks', 'uit die indeks en werkboom'). The article is the
         established pattern ('die indeks' after prepositions, 47 occurrences,
         e.g. 'Gids %s is in die indeks'); the same omission recurs in the
         other y/n/q/a/d help texts in this batch and in the add-patch prompts
         ('Verwerp modusverandering uit indeks en werkboom').
       - suggest-msgstr: "y - verwerp hierdie brok uit die indeks en
         werkboom\\nn - moenie hierdie brok uit die indeks en werkboom verwerp
         nie\\nq - verlaat; moenie hierdie brok of enige van die oorblywendes
         verwerp nie\\na - verwerp hierdie brok en alle latere brokke in die
         lêer\\nd - moenie hierdie brok of enige van die latere brokke in die
         lêer verwerp nie\\n"

  215. "y - discard this hunk from worktree\\nn - do not discard this hunk from
         worktree\\nq - quit; do not discard this hunk or any of the remaining
         ones\\na - discard this hunk and all later hunks in the file\\nd - do
         not discard this hunk or any of the later hunks in the file\\n"
       - score: 2
       - description: Grammar: the definite article is missing after the
         preposition — bare singular 'indeks'/'werkboom' should take 'die' ('op
         die indeks', 'uit die indeks en werkboom'). The article is the
         established pattern ('die indeks' after prepositions, 47 occurrences,
         e.g. 'Gids %s is in die indeks'); the same omission recurs in the
         other y/n/q/a/d help texts in this batch and in the add-patch prompts
         ('Verwerp modusverandering uit indeks en werkboom').
       - suggest-msgstr: "y - verwerp hierdie brok uit die werkboom\\nn -
         moenie hierdie brok uit die werkboom verwerp nie\\nq - verlaat; moenie
         hierdie brok of enige van die oorblywendes verwerp nie\\na - verwerp
         hierdie brok en alle latere brokke in die lêer\\nd - moenie hierdie
         brok of enige van die latere brokke in die lêer verwerp nie\\n"

  216. "you may want to cleanup or recover these."
       - score: 2
       - description: Consistency: the formal pronoun 'u' is used here, but the
         dominant register in this file is the informal 'jy/jou' (287 vs 60
         occurrences), and the sibling entries in this batch all use 'jy/jou'
         (e.g. 'jy het geplaasde veranderinge in jou werkboom', 'jy moet 'n
         gids spesifiseer', 'jou huidige tak'). The u/jy mix is a file-wide
         issue; use 'jy/jou' here for local consistency.
       - suggest-msgstr: "jy wil dit dalk opruim of herstel."

  217. "you may want to set your %s variable to at least %d and retry the
         command."
       - score: 2
       - description: Consistency: the formal pronoun 'u' is used here, but the
         dominant register in this file is the informal 'jy/jou' (287 vs 60
         occurrences), and the sibling entries in this batch all use 'jy/jou'
         (e.g. 'jy het geplaasde veranderinge in jou werkboom', 'jy moet 'n
         gids spesifiseer', 'jou huidige tak'). The u/jy mix is a file-wide
         issue; use 'jy/jou' here for local consistency.
       - suggest-msgstr: "jy wil dalk jou %s-veranderlike op ten minste %d stel
         en die opdrag weer probeer."

  218. "you must specify path(s) to restore"
       - score: 2
       - description: Grammar: the English optional-plural notation 'path(s)'
         is imitated as 'pad(de)', but 'padde' is not a valid Afrikaans plural
         — the plural of 'pad' is 'paaie' (63 occurrences elsewhere in this
         file, e.g. 'gebruik relatiewe paaie vir werkbome', 'wys relatiewe
         paaie'). Render the optional plural as 'pad/paaie' or simply use
         'paaie'.
       - suggest-msgstr: "jy moet pad/paaie spesifiseer om te herstel"

  219. "your sparse-checkout file may have issues: pattern '%s' is repeated"
       - score: 2
       - description: Consistency: the formal pronoun 'u' is used here, but the
         dominant register in this file is the informal 'jy/jou' (287 vs 60
         occurrences), and the sibling entries in this batch all use 'jy/jou'
         (e.g. 'jy het geplaasde veranderinge in jou werkboom', 'jy moet 'n
         gids spesifiseer', 'jou huidige tak'). The u/jy mix is a file-wide
         issue; use 'jy/jou' here for local consistency.
       - suggest-msgstr: "jou yl-uitcheck-lêer het dalk probleme: patroon '%s'
         word herhaal"

For full review details, see the report JSON file
