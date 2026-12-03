🔍 Review Report

  - Review score: 87/100
  - Total entries: 178
  - Perfect (no issue): 139
  - With issues: 39

  - Critical (score 0): 6
  - Major (score 1): 18
  - Minor (score 2): 15

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (score < 3)

    1. "Did you mean to use: git push %s %s?"
       - score: 0
       - description: Critical formatting error: the source has no backticks, but
         the translation adds Markdown/code backticks around the command. This
         changes the displayed string and is inconsistent with the sibling entry
         'Did you mean to use: git branch --set-upstream-to=%s/%s?'.
       - suggest-msgstr: "An raibh sé i gceist agat git push %s %s a úsáid?"

    2. "You are in the middle of an am session -- cannot amend."
       - score: 0
       - description: Critical semantic error: 'am session' refers to a 'git am'
         (apply mailbox) session, not a morning ('maidine') session. The
         translation is nonsensical in a Git context.
       - suggest-msgstr: "Tá tú i lár seisiúin am -- ní féidir leasú a dhéanamh."

    3. "cannot do a partial commit during an am session."
       - score: 0
       - description: Critical semantic error: 'am session' is the 'git am'
         command session, not 'morning' ('am' as a time abbreviation). The
         current translation is misleading.
       - suggest-msgstr: "ní féidir tiomantas páirteach a dhéanamh le linn
         seisiún am."

    4. "could not open bitmap for base MIDX"
       - score: 0
       - description: Critical corruption/terminology error: 'bảnmhapa' contains
         the non-Irish character 'ả' (U+1EA3, Latin a with hook above), likely a
         corruption of 'bitmap'. Replace with an Irish rendering such as 'maip'
         or 'léarscáil bhite'. Also, the word order 'don MIDX bonn' is awkward;
         prefer 'don bhun-MIDX'.
       - suggest-msgstr: "níorbh fhéidir an maip don bhun-MIDX a oscailt"

    5. "dropping this commit would overwrite local changes; aborting"
       - score: 0
       - description: Critical semantic error: 'this commit' is mistranslated as
         'an t-ionchur' (this input). It should refer to the commit being
         dropped. Use 'an tiomantas seo'.
       - suggest-msgstr: "scriosfadh an tiomantas seo athruithe áitiúla; ag cur
         deireadh leis an oibríocht"

    6. "git refs delete [--message=<reason>] [--no-deref] <ref> [<old-value>]"
       - score: 0
       - description: Critical accuracy error: the source is the 'git refs
         delete' subcommand syntax, but the translation copied the 'git refs
         create' syntax (including --create-reflog and <new-value>). This
         misrepresents the command and will mislead users.
       - suggest-msgstr: "git refs delete [--message=<údar>] [--no-deref]
         <tagairt> [<seanluach>]"

    7. "'%s' does not point to a commit for %s"
       - score: 1
       - description: Terminology inconsistency: 'commit' is predominantly
         translated as 'tiomantas' in this PO file (160 occurrences versus 29 for
         'gealltanas'). New entries should use the dominant term 'tiomantas'.
       - suggest-msgstr: "ní dhíríonn '%s' ar thiomantas do %s"

    8. "(EXPERIMENTAL!) git replay ([--contained] --onto=<newbase> |
       --advance=<branch> | --revert=<branch>)\\n[--ref=<ref>]
       [--ref-action=<mode>] [--linearize] <revision-range>"
       - score: 1
       - description: Accuracy error: '--ref=<ref>' is translated as
         '--ref=<tag>', but a Git ref is broader than a tag (it can be a branch,
         tag, or other reference). Use a neutral rendering such as
         '--ref=<tagairt>' or keep 'ref' untranslated.
       - suggest-msgstr: "(TURGNAMHACH!) git replay ([--contained] --onto=<bonn
         nua> | --advance=<brainse> | --revert=<brainse>)\\n[--ref=<tagairt>]
         [--ref-action=<modh>] [--linearize] <raon-leasuithe>"

    9. "Branch name '%s' appears in multiple remotes:"
       - score: 1
       - description: Terminology inconsistency: the file translates 'branch'
         almost exclusively as 'brainse' (195 occurrences); 'craobh/craoige'
         appears only here. Use 'brainse' for consistency.
       - suggest-msgstr: "Tá ainm na brainse '%s' le feiceáil i roinnt ciandaí:"

    10. "Run 'git remote set-head %s %s' to follow the change, or modify\\neither
          of the 'remote.%s.followRemoteHEAD' or
          'fetch.followRemoteHEAD'\\nconfiguration variables to handle the
          situation differently.\\n\\nUsing this specific setting\\n\\n    git
          config set remote.%s.followRemoteHEAD warn-if-not-%s\\n\\nwill suppress
          the warning until the remote changes HEAD to something else."
        - score: 1
        - description: Terminology inconsistency: this entry uses 'cianstóras'
          for 'remote', while the rest of the file uses 'cianda'. Also, the code
          example 'git config set...' should preserve the four-space indentation
          from the source.
        - suggest-msgstr: "Rith 'git remote set-head %s %s' chun an t-athrú a
          leanúint, nó déan mionathrú\\nar cheachtar de na hathróga cumraíochta
          'remote.%s.followRemoteHEAD' nó 'fetch.followRemoteHEAD'\\nchun
          déileáil leis an gcás ar bhealach difriúil.\\n\\nMá úsáidtear an socrú
          sonrach seo\\n\\n    git config set remote.%s.followRemoteHEAD
          warn-if-not-%s\\n\\ncuirfear bac ar an rabhadh go dtí go n-athróidh an
          cianda an HEAD go rud éigin eile."

    11. "cannot create reference with null new object ID"
        - score: 1
        - description: Technical integrity: 'null' is left untranslated. In Irish
          error messages this should be rendered as 'ina neamhní' or 'nialas'.
          Also, the file elsewhere uses 'tagartha' for reference; 'tagairt' is a
          verb/noun mismatch.
        - suggest-msgstr: "ní féidir tagartha a chruthú le haitheantas réada nua
          atá ina neamhní"

    12. "cannot delete reference with null old object ID"
        - score: 1
        - description: Technical integrity: 'ID' and 'null' are left
          untranslated. Use 'aitheantas' and 'neamhní'. The compound
          'sean-oibiachta' is also awkward; prefer 'sean-réada'.
        - suggest-msgstr: "ní féidir an tagartha a scriosadh nuair a bhfuil
          aitheantas an tsean-réada ina neamhní"

    13. "couldn't normalize advertised url '%s', ignoring this remote"
        - score: 1
        - description: Terminology inconsistency: 'remote' is translated as
          'cianchóras' here, while the dominant term in this file is 'cianda'.
          Keep 'cianda' for consistency.
        - suggest-msgstr: "níorbh fhéidir an URL fógartha '%s' a normalú; ag
          déanamh neamhaird den cianda seo"

    14. "create requires reference name and an object ID"
        - score: 1
        - description: Technical integrity: 'ID' is left untranslated. Use
          'aitheantas réada' to match Irish technical style.
        - suggest-msgstr: "Teastaíonn ainm tagartha agus aitheantas réada le
          haghaidh 'create'"

    15. "delete requires reference name and an optional old object ID"
        - score: 1
        - description: Technical integrity: 'ID' is untranslated and
          'sean-oibiachta' is an awkward compound. Use 'aitheantas sean-réada'.
        - suggest-msgstr: "teastaíonn ainm tagartha agus aitheantas sean-réada
          roghnach ón oibríocht scriosta"

    16. "drop merge commits, replaying only non-merge commits"
        - score: 1
        - description: Terminology inconsistency: 'commit' is rendered as
          'gealltanas' instead of the dominant 'tiomantas'. Standardize to
          'tiomantas'.
        - suggest-msgstr: "fág ar lár na dtiomantas cumaisc, agus ná hathsheinn
          ach na tiomanta nach tiomanta cumaisc iad"

    17. "dump edge commits to <file>"
        - score: 1
        - description: Terminology inconsistency: 'commit' is rendered as
          'gealltanas' instead of the dominant 'tiomantas'. Use 'tiomantas'.
        - suggest-msgstr: "dumpáil tiomantas imeallacha chuig <comhad>"

    18. "failed to commit ODB transaction"
        - score: 1
        - description: Semantic error: 'commit' here is a verb meaning to
          finalize/apply a transaction, not to fulfill ('a chomhlíonadh'). Use a
          verb such as 'a dheimhniú' or 'a chur i bhfeidhm'.
        - suggest-msgstr: "theip ar an idirbheart ODB a dheimhniú"

    19. "failed to get object info from the remote: %s"
        - score: 1
        - description: Terminology inconsistency: 'remote' is translated as
          'cianchóras', while the dominant term in the file is 'cianda'.
        - suggest-msgstr: "theip ar fhaisnéis an réada a fháil ón gcianda: %s"

    20. "generated remote name '%s' from advertised url '%s' is invalid, ignoring
          this remote"
        - score: 1
        - description: Terminology inconsistency: 'remote' is rendered as 'suíomh
          cianda' (remote site) at the end, while the file's standard term is the
          noun 'cianda'. Keep 'cianda' for consistency.
        - suggest-msgstr: "tá an t-ainm cianda '%s', a gineadh ón URL fógartha
          '%s', neamhbhailí; á neamhaird a dhéanamh den cianda seo"

    21. "how to handle signed commits"
        - score: 1
        - description: Terminology inconsistency: 'commit' is rendered as
          'gealltanas' instead of the dominant 'tiomantas' used throughout the
          file.
        - suggest-msgstr: "conas déileáil le tiomanta shínithe"

    22. "must supply valid remote when using remote-object-info"
        - score: 1
        - description: Terminology inconsistency: 'remote' is translated as the
          ad-hoc compound 'cianréad', while the file's standard term is 'cianda'.
          Use 'cianda'.
        - suggest-msgstr: "ní mór cianda bailí a sholáthar agus
          remote-object-info á úsáid"

    23. "remote does not support object-info"
        - score: 1
        - description: Terminology inconsistency: 'remote' is translated as
          'cianchóras', while the dominant term in this file is 'cianda'.
        - suggest-msgstr: "ní thacaíonn an cianda le object-info"

    24. "unable to read tree object for commit '%s'"
        - score: 1
        - description: Terminology inconsistency: 'commit' is rendered as
          'gealltanas' instead of the dominant 'tiomantas'.
        - suggest-msgstr: "ní féidir an réad crann don tiomantas '%s' a léamh"

    25. "--big-file-threshold: argument must be a non-negative integer"
        - score: 2
        - description: Formatting issue: the translation contains spurious
          zero-width spaces (U+200B) after 'bheadh'. These invisible characters
          can corrupt display and diffs.
        - suggest-msgstr: "--big-file-threshold: ní mór gur slánuimhir
          neamhdhiúltach a bheadh sa argóint"

    26. "--max-pack-size: argument must be a non-negative integer"
        - score: 2
        - description: Formatting issue: spurious zero-width spaces (U+200B)
          after 'bheadh'. Clean them for consistency with the rest of the file.
        - suggest-msgstr: "--max-pack-size: ní mór gur slánuimhir neamhdhiúltach
          a bheadh sa argóint"

    27. "Auto-creating promisor remote '%s' for URL '%s'\\n"
        - score: 2
        - description: Style/grammar: the colon after 'huathoibríoch' breaks the
          natural flow of the Irish progressive construction. Remove the colon to
          match the source structure.
        - suggest-msgstr: "Á chruthú go huathoibríoch cianda gealltóra '%s' don
          URL '%s'\\n"

    28. "If you meant to check out a remote tracking branch on <remote>,\\nyou
          can do so by fully qualifying the name with the --track option:\\n\\n
          git %s --track <remote>/%s\\n\\nIf you'd like to always have checkouts
          of an ambiguous name prefer\\none remote, e.g. the 'origin' remote,
          consider setting\\ncheckout.defaultRemote=origin in your config."
        - score: 2
        - description: Formatting issue: the source indents the example command
          with four spaces ('    git %s...'), but the translation removes the
          indentation. Preserve the leading spaces so the example renders
          correctly.
        - suggest-msgstr: "Más mian leat brainse rianaithe cianda ar <remote> a
          tharraingt anuas (checkout),\\nis féidir leat é sin a dhéanamh tríd an
          ainm a shonrú go hiomlán leis an rogha --track:\\n\\n    git %s --track
          <remote>/%s\\n\\nMás fearr leat go roghnófaí cianda áirithe i gcónaí —
          mar shampla an cianda 'origin' —\\nnuair a tharraingítear anuas brainse
          a bhfuil ainm débhríoch air,\\nsmaoinigh ar
          checkout.defaultRemote=origin a shocrú i do chumraíocht."

    29. "If you meant to create a worktree from a remote tracking branch
          on\\n<remote>, you can do so by:\\n\\n    git worktree add -b %s %s
          <remote>/%s\\n\\nIf you'd like to always prefer some remote, e.g.
          'origin',\\nconsider setting checkout.defaultRemote=origin in your
          config."
        - score: 2
        - description: Formatting issue: the example command should keep the
          four-space indentation from the source ('    git worktree...'). The
          translation removes it.
        - suggest-msgstr: "Más é an rún agat 'worktree' a chruthú ó bhrainse
          rianaithe cianda ar\\n<remote>, is féidir leat é sin a dhéanamh mar
          seo:\\n\\n    git worktree add -b %s %s <remote>/%s\\n\\nMás fearr leat
          i gcónaí cianda áirithe a úsáid, e.g. 'origin',\\nsmaoinigh ar
          checkout.defaultRemote=origin a shocrú i do chumraíocht."

    30. "If you need a replacement:\\n\\n- Read
          https://git-scm.com/docs/BreakingChanges.html.\\n\\n- Check what others
          on the mailing list suggest as a replacement:\\n
          https://lore.kernel.org/git/?q=%s\\n\\n- Send an email to
          <git@vger.kernel.org> asking for help, only if\\n  suggestions by
          others do not work for you.\\n\\n"
        - score: 2
        - description: Formatting issue: continuation lines for the second and
          third bullet items should be indented with two spaces as in the source
          ('  https://...' and '  suggestions...'). The translation removes the
          indentation.
        - suggest-msgstr: "Má theastaíonn ionadach uait:\\n\\n- Léigh
          https://git-scm.com/docs/BreakingChanges.html.\\n\\n- Féach cad a
          mholann daoine eile ar an liosta seoltaí mar ionadach:\\n
          https://lore.kernel.org/git/?q=%s\\n\\n- Seol ríomhphost chuig
          <git@vger.kernel.org> ag lorg cabhrach, ach amháin mura n-oibríonn na
          moltaí ó dhaoine eile duit.\\n"

    31. "are --(import|export)-marks= paths relative to '.git/info/fast-import'?"
        - score: 2
        - description: Minor accuracy issue: the source asks about 'paths'
          without an article, but the translation inserts 'na' (the). Remove the
          article to match the source.
        - suggest-msgstr: "an bhfuil cosáin --(import|export)-marks= i gcoibhneas
          le '.git/info/fast-import'?"

    32. "base MIDX for incremental writes"
        - score: 2
        - description: Terminology/style: 'incremental' is rendered as the
          non-standard 'incriminteacha'. Consider 'scríobhanna incriminteacha'
          only if it is the established project term; otherwise use a clearer
          form such as 'scríobhanna incriminteacha' or verify the spelling
          against the glossary.
        - suggest-msgstr: "bunús MIDX le haghaidh scríobhanna incriminteacha"

    33. "git history drop <commit> [--dry-run] [--update-refs=(branches|head)]
          [--empty=(drop|keep|abort)]"
        - score: 2
        - description: Terminology inconsistency: '<commit>' is left untranslated
          while other command help strings translate '<branch>' and '<ref>'. Use
          '<tiomantas>' for consistency.
        - suggest-msgstr: "git history drop <tiomantas> [--dry-run]
          [--update-refs=(branches|head)] [--empty=(drop|keep|abort)]"

    34. "import marks from <file> if it exists"
        - score: 2
        - description: Placeholder inconsistency: the sibling entry 'import marks
          from <file>' translates the placeholder as '<comhad>', but this entry
          leaves '<file>' untranslated. Use '<comhad>' for consistency.
        - suggest-msgstr: "iompórtáil marcanna ó <comhad> má tá sé ann"

    35. "object-info: object %s has invalid type '%s'"
        - score: 2
        - description: Terminology inconsistency: 'object-info' is translated as
          'eolas-réada' here, while other entries keep the English command name
          'object-info'. Keep it consistent.
        - suggest-msgstr: "object-info: tá cineál neamhbhailí '%s' ag an réad %s"

    36. "object-info: unknown attribute '%s'"
        - score: 2
        - description: Terminology inconsistency: 'object-info' should remain
          'object-info' to match the rest of the file, not 'eolas-réada'.
        - suggest-msgstr: "object-info: tréith anaithnid '%s'"

    37. "object-info: unrequested 'type' attribute"
        - score: 2
        - description: Consistency issue: the sibling entry 'object-info:
          unrequested size attribute' uses 'nár iarradh' (was not requested),
          while this entry uses 'gan iarraidh' (without request). Use the same
          construction for both.
        - suggest-msgstr: "object-info: tréith 'type' nár iarradh"

    38. "only show which objects would be dropped"
        - score: 2
        - description: Semantic nuance: 'dropped' in this Git context means
          omitted/skipped, not released/loosened ('scaoilfí'). Prefer 'a
          dhortófaí' or 'a fhágfadh ar lár'.
        - suggest-msgstr: "ná taispeáin ach na réada a dhortófaí"

    39. "unrecognized fetch.followRemoteHEAD value '%s' ignored"
        - score: 2
        - description: Terminology: 'unrecognized' is rendered as the
          non-standard 'ana-aitheanta'. The standard Irish term is 'anaithnid'
          (unknown).
        - suggest-msgstr: "luach fetch.followRemoteHEAD anaithnid '%s' neamhaird
          déanta air"

For full review details, see the report JSON file

