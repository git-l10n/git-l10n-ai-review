🔍 Review Report

  - Review score: 94/100
  - Total entries: 186
  - Perfect (no issue): 161
  - With issues: 25

  - Critical (score 0): 0
  - Major (score 1): 8
  - Minor (score 2): 17

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (score < 3)

    1. "'%s' is not a valid push target"
       - score: 1
       - description: Grammar: adjective-noun gender agreement. 'sändmål' is a
         neuter noun (ett mål) and takes 'giltigt', not 'giltig'.
       - suggest-msgstr: "”%s” är inte ett giltigt sändmål"

    2. "--drop-filtered requires a promisor remote"
       - score: 1
       - description: Terminology/semantic error: 'a promisor remote' is
         translated as 'ett kontraktsnamn' (a contract *name*). Established file
         conventions are promisor -> 'kontrakt' and remote -> 'fjärr' (en-word,
         cf. 'ignorerar denna fjärr'), so the correct rendering is 'en
         kontraktsfjärr', as used in the sibling message 'Skapar kontraktsfjärr
         ”%s” från URL:en ”%s”'.
       - suggest-msgstr: "--drop-filtered kräver en kontraktsfjärr"

    3. "If you need a replacement:\\n\\n- Read
       https://git-scm.com/docs/BreakingChanges.html.\\n\\n- Check what others
       on the mailing list suggest as a replacement:\\n
       https://lore.kernel.org/git/?q=%s\\n\\n- Send an email to
       <git@vger.kernel.org> asking for help, only if\\n  suggestions by others
       do not work for you.\\n\\n"
       - score: 1
       - description: Grammar: in a list of imperative bullet points ('Läs',
         'Se'), 'Sända en e-post' uses the infinitive instead of the imperative
         'Sänd' (established usage in this file, e.g. 'Sänd en uppsättning
         patchar som e-post'). Also 'en e-post' treats the uncountable 'e-post'
         as countable; 'e-post' or 'ett e-postmeddelande' is idiomatic.
       - suggest-msgstr: "Om du behöver en ersättning:\\n\\n- Läs
         https://git-scm.com/docs/BreakingChanges.html.\\n\\n- Se vad andra på
         sändlistan föreslår som ersättning:\\n
         https://lore.kernel.org/git/?q=%s\\n\\n- Sänd e-post till
         <git@vger.kernel.org> för att be om hjälp,\\n  men bara om andras
         förslag inte fungerar för dig.\\n\\n"

    4. "Run 'git remote set-head %s %s' to follow the change, or modify\\neither
       of the 'remote.%s.followRemoteHEAD' or
       'fetch.followRemoteHEAD'\\nconfiguration variables to handle the
       situation differently.\\n\\nUsing this specific setting\\n\\n    git
       config set remote.%s.followRemoteHEAD warn-if-not-%s\\n\\nwill suppress
       the warning until the remote changes HEAD to something else."
       - score: 1
       - description: Technical name corruption: the config variable
         'remote.%s.followRemoteHEAD' is written as 'remote %s.followRemoteHEAD'
         (dot replaced by a space), which breaks the literal variable name a user
         would copy. Two minor points: 'configuration variables' is rendered as
         'konfigurationsflaggan' ('config flag') instead of
         'konfigurationsvariabeln', and 'till fjärren ändrar HEAD' should use the
         conjunction 'tills' ('until').
       - suggest-msgstr: "Kör ”git remote set-head %s %s” för att följa
         ändringen, eller ändra\\nantingen konfigurationsvariabeln
         ”remote.%s.followRemoteHEAD” eller\\n”fetch.followRemoteHEAD” för att
         hantera situationen på ett annat sätt.\\n\\nOm du använder denna
         specifika inställning\\n\\n    git config set remote.%s.followRemoteHEAD
         warn-if-not-%s\\n\\ninaktiverar varningen tills fjärren ändrar HEAD till
         något annat."

    5. "cannot delete reference with null old object ID"
       - score: 1
       - description: Semantic reversal: 'old object ID' is translated as 'nytt
         objekt-ID' ('new object ID'). The sibling create message correctly uses
         'nytt' for 'new', and the delete input description correctly uses
         'gammalt' for 'old', confirming 'gammalt' is intended here.
       - suggest-msgstr: "kan inte ta bort referens med gammalt objekt-ID som är
         null"

    6. "object-info: unknown attribute '%s'"
       - score: 1
       - description: Grammar: 'attribut' is a neuter noun, so the adjective must
         be the neuter form 'okänt'; 'okänd attribut' mixes adjective genders.
         The sibling entries in the same feature correctly use neuter forms
         ('dubblerat', 'oefterfrågat').
       - suggest-msgstr: "object-info: okänt attribut ”%s”"

    7. "remote-object-info does not support short oids, %d characters required"
       - score: 1
       - description: Word-form error: 'stöda' is not the standard Swedish verb
         for 'support' ('stödja'; 'stöda' means 'to push/nudge'). The file
         consistently uses 'stöder' elsewhere; two pre-existing spots share the
         same 'stöda' slip and should ideally be fixed too. Also 'short oids'
         (plural) is rendered as singular 'kort OID'.
       - suggest-msgstr: "remote-object-info stöder inte korta OID, %d tecken
         krävs"

    8. "with --delete-merged, only print which branches would be deleted"
       - score: 1
       - description: Tense/semantic error: 'would be deleted' is rendered as
         'som tagits bort' ('that have been deleted', present perfect) instead of
         a conditional future ('som skulle tas bort'). In the --dry-run context
         this wrongly tells the user the branches were already deleted.
       - suggest-msgstr: "för --delete-merged, visa endast vilka grenar som
         skulle tas bort"

    9. "'%s' does not point to a commit for %s"
       - score: 2
       - description: Semantic drift: 'verkar inte peka' ('does not appear to
         point') adds an uncertainty nuance absent from the factual source 'does
         not point to'. This mirrors the pre-existing entry for "'%s' does not
         point to a commit" but is still a distortion of the source meaning.
       - suggest-msgstr: "”%s” pekar inte på en incheckning för %s"

    10. "--dry-run only takes effect with --drop-filtered"
        - score: 2
        - description: Vague rendering: 'gör endast någonting tillsammans med'
          ('only does something together with') is colloquial and imprecise; 'har
          endast effekt tillsammans med' matches 'only takes effect with'.
        - suggest-msgstr: "--dry-run har endast effekt tillsammans med
          --drop-filtered"

    11. "Auto-creating promisor remote '%s' for URL '%s'\\n"
        - score: 2
        - description: The 'Auto-' (automatic) nuance is dropped: 'Skapar
          kontraktsfjärr' says just 'creating promisor remote'. Also 'for URL' is
          rendered as 'från URL:en' ('from the URL') instead of 'för' ('for').
        - suggest-msgstr: "Skapar automatiskt kontraktsfjärr ”%s” för URL:en
          ”%s”\\n"

    12. "Did you mean to use: git push %s %s?"
        - score: 2
        - description: Consistency: the identical source pattern 'Did you mean to
          use: git ...' is rendered 'Menade du att använda' in the sibling branch
          message and in 7 other places in the file; 'Tänkte du använda' deviates
          from the established wording.
        - suggest-msgstr: "Menade du att använda: git push %s %s?"

    13. "If you meant to check out a remote tracking branch on <remote>,\\nyou
          can do so by fully qualifying the name with the --track option:\\n\\n
          git %s --track <remote>/%s\\n\\nIf you'd like to always have checkouts
          of an ambiguous name prefer\\none remote, e.g. the 'origin' remote,
          consider setting\\ncheckout.defaultRemote=origin in your config."
        - score: 2
        - description: Two minor points: (1) 'menade checka ut' misses the
          infinitive marker 'att' required in written Swedish ('menade att checka
          ut'); (2) 'spårad fjärrgren' deviates from the dominant file convention
          'fjärrspårande gren' (13 vs 3 occurrences).
        - suggest-msgstr: "Om du menade att checka ut en fjärrspårande gren på
          <fjärr>, kan du\\ngöra det genom att ange hela namnet med flaggan
          --track:\\n\\n    git %s --track <fjärr>/%s\\n\\nOm du alltid vill att
          utcheckningar med tvetydiga namn ska\\nföredra en fjärr, t.ex. fjärren
          ”origin” kan du ställa in\\ncheckout.defaultRemote=origin i din
          konfiguration."

    14. "If you meant to create a worktree from a remote tracking branch
          on\\n<remote>, you can do so by:\\n\\n    git worktree add -b %s %s
          <remote>/%s\\n\\nIf you'd like to always prefer some remote, e.g.
          'origin',\\nconsider setting checkout.defaultRemote=origin in your
          config."
        - score: 2
        - description: Grammar/consistency: 'överväg att ställa
          checkout.defaultRemote=origin' misses the particle 'in'; the
          established phrasing is 'ställa in' (16 occurrences), as in the sibling
          message rendered 'kan du ställa in checkout.defaultRemote=origin'.
        - suggest-msgstr: "Om du tänkte skapa en arbetskatalog från en
          fjärrspårande gren på\\n<fjärr> kan du göra det med:\\n\\n    git
          worktree add -b %s %s <fjärr>/%s\\n\\nOm du alltid vill föredra en
          fjärr, t.ex. fjärren ”origin”,\\növerväg att ställa in
          checkout.defaultRemote=origin i din konfiguration."

    15. "cannot do a partial commit during a revert."
        - score: 2
        - description: Spelling: 'återställnning' has one extra 'n'; the correct
          form is 'återställning' (used correctly 6 times elsewhere in the file).
        - suggest-msgstr: "kan inte utföra en delvis incheckning under en
          återställning."

    16. "cannot drop merge commit: %s"
        - score: 2
        - description: Terminology: 'merge commit' is established as
          'sammanslagningsincheckning' in this file (e.g. 'kan inte dela
          sammanslagningsincheckning'); 'kasta sammanslagning' drops the 'commit'
          component.
        - suggest-msgstr: "kan inte kasta sammanslagningsincheckning: %s"

    17. "could not update working tree to new commit %s"
        - score: 2
        - description: Preposition: 'update ... to new commit' should be
          'uppdatera ... till den nya incheckningen'; 'för den nya incheckningen'
          ('for the new commit') slightly shifts the meaning.
        - suggest-msgstr: "kunde inte uppdatera arbetskatalogen till den nya
          incheckningen %s"

    18. "generated remote name '%s' from advertised url '%s' is invalid, ignoring
          this remote"
        - score: 2
        - description: Grammar: 'fjärrnamn' is a neuter noun, so the predicative
          adjective must be 'ogiltigt' to agree with 'genererat'; 'är ogiltig'
          mixes adjective genders.
        - suggest-msgstr: "genererat fjärrnamn ”%s” från deklarerad URL ”%s” är
          ogiltigt, ignorerar denna fjärr"

    19. "limit to cheap rename/copy detection if the number of rename/copy
          targets exceeds this value"
        - score: 2
        - description: Compound-word error: 'kopie-detektering' uses the
          non-existent stem 'kopie-'; the standard combining form is
          'kopierings-' (cf. 'kopieringsunderlag'). A phrasing with plain nouns
          reads more naturally.
        - suggest-msgstr: "begränsa till billig detektering av namnbyte/kopiering
          om antalet namnbyten/kopior överskrider detta värde"

    20. "object-info requires protocol v2"
        - score: 2
        - description: Terminology: object-info is a protocol *capability*, not a
          command; the sibling message correctly says 'kapabiliteten
          ”object-info”'. 'kommandot ”object-info”' mislabels it and is
          inconsistent within the same feature.
        - suggest-msgstr: "kapabiliteten ”object-info” kräver protokoll v2"

    21. "print only branches whose upstream matches <branch> (repeatable)"
        - score: 2
        - description: Placeholder mismatch: the source placeholder is <branch>
          but the translation renders it as <mönster> ('pattern'); the sibling
          '--delete-merged' help correctly reserves <mönster> for the source
          <pattern>. <branch> should stay <gren> as in the other git branch
          synopsis lines.
        - suggest-msgstr: "visa endast grenar med uppström som motsvarar <gren>
          (kan repeteras)"

    22. "refusing to perform update with empty message"
        - score: 2
        - description: Grammar: the established file convention for such git
          refusals is the present tense 'vägrar' (e.g. 'vägrar städa', 'vägrar
          hämta'); the infinitive 'vägra' reads unidiomatically here.
        - suggest-msgstr: "vägrar utföra uppdatering med tomt meddelande"

    23. "remote does not support object-info"
        - score: 2
        - description: Terminology: 'remote' is rendered as 'servern' ('the
          server'), deviating from the file-wide remote -> 'fjärr' mapping (the
          sibling message 'must supply valid remote when using
          remote-object-info' correctly uses 'fjärr'). 'servern' is reserved for
          source 'server'.
        - suggest-msgstr: "fjärren stöder inte object-info"

    24. "suppress commit descriptions, only provides commit count"
        - score: 2
        - description: Minor omission: 'commit descriptions' loses the 'commit'
          qualifier ('inchecknings-'); ambiguity is low in the shortlog context,
          but 'incheckningsbeskrivningar' would be faithful and consistent with
          'antal incheckningar' in the same sentence.
        - suggest-msgstr: "undertryck incheckningsbeskrivningar, visa endast
          antal incheckningar"

    25. "unable to read tree object for commit '%s'"
        - score: 2
        - description: Semantic addition: 'tree object' is translated as
          'rot-trädobjektet' ('the *root* tree object'); the source says only
          'tree object'. The file reserves 'rot-träd' for source 'root tree'
          (e.g. 'root tree OID for commit %s' -> 'rot-trädets OID').
        - suggest-msgstr: "kan inte läsa trädobjektet för incheckningen ”%s”"

For full review details, see the report JSON file
