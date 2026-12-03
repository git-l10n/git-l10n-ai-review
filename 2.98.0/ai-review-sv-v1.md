🔍 Review Report

  - Review file: po/sv.po
  - Review range: 981b7c0e4b^..981b7c0e4b
  - Base commit: 566b6997dd47 (981b7c0e4b^)
  - Head commit: 981b7c0e4b6a (981b7c0e4b)
  - Commits: 1
    - 981b7c0e4b6a l10n: sv.po: Update Swedish translation

  - Review score: 96/100
  - Total entries: 117
  - Perfect (no issue): 104
  - With issues: 13

  - Critical (P0): 0
  - Major (P1): 2
  - Minor (P2): 11

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. "--merge requires an ongoing merge, cherry-pick, revert or rebase"
     - Severity: P1
     - description: Terminology inconsistency: 'revert' is rendered as
       'återställning', but this file consistently keeps the Git operation name
       as 'revert' (e.g. "revert- eller cherry-pick-sekvens", "”revert”
       misslyckades"). 'Återställning' can be confused with reset/restore. Keep
       'revert' (quoted, like the adjacent 'cherry-pick').
     - suggest-msgstr: "--merge kräver en pågående sammanslagning,
       ”cherry-pick”, ”revert” eller ombasering"

  2. "the following branches cannot be rewritten as descendants of the squashed
       commit:%s"
     - Severity: P1
     - description: Accuracy error: msgid has the singular 'the squashed
       commit', but the translation uses the plural 'de tillplattade
       incheckningarna' ('the squashed commits'). The branches descend from one
       resulting (squashed) commit, so use the singular definite form.
     - suggest-msgstr: "följande grenar kan inte skrivas om som ättlingar till
       den tillplattade incheckningen:%s"

  3. "You're on a case-insensitive filesystem, and the remote you are\\ntrying
       to fetch from has references that only differ in casing. It\\nis
       impossible to store such references with the 'files' backend. You\\ncan
       either accept this as-is, in which case you won't be able to\\nstore all
       remote references on disk. Or you can alternatively\\nmigrate your
       repository to use the 'reftable' backend with the\\nfollowing
       command:\\n\\n    git refs migrate
       --ref-storage-format=reftable\\n\\nPlease keep in mind that not all
       implementations of Git support this\\nnew format yet. So if you use
       tools other than Git to access this\\nrepository it may not be an option
       to migrate to reftables.\\n"
     - Severity: P2
     - description: Accuracy/precision: 'not all implementations of Git support
       this new format yet' is rendered as 'alla implementationer av Git ännu
       inte stöder detta format'. The unambiguous Swedish word order for 'not
       all' is 'inte alla', and the adjective 'nya' ('new') is dropped. Suggest
       'inte alla implementationer ... detta nya format'.
     - suggest-msgstr: "Du är på ett skiftlägesokänsligt filsystem och fjärren
       du försöker\\nhämta från har referenser vars namn bara varierar i små
       och stora\\nbokstäver. Det är inte möjligt att spara sådana referenser
       med\\n”files”-bakändan. Du kan antingen godta det som det är, i
       vilket\\nfall du inte kommer kunna lagra alla fjärr-referenser på
       disken.\\nEller så kan du migrera ditt arkiv till att använda
       bakändan\\n”reftable” med hjälp av följande kommando:\\n\\n    git refs
       migrate --ref-storage-format=reftable\\n\\nTänk på att inte alla
       implementationer av Git ännu stöder detta nya\\nformat. Så om du
       använder andra verktyg än Git för att läsa detta\\narkiv är migrering
       till referenstabeller kanske inte ett alternativ.\\n"

  4. "cannot squash down to root commit"
     - Severity: P2
     - description: Consistency: every other message about squashing uses the
       verb phrase 'platta till' (e.g. "kan inte platta till %s (%s)", "inget
       att platta till"), but here 'platta ihop' is used. Use 'platta till' for
       consistency.
     - suggest-msgstr: "kan inte platta till ända ned till rotincheckningen"

  5. "missing value for option rebase.missingCommitsCheck. Ignoring."
     - Severity: P2
     - description: Consistency/accuracy: (1) the established phrasing in this
       file is 'värde saknas för ...' (cf. the adjacent "värde saknas för
       ”fetch.followRemoteHEAD”"), not 'saknat värde för'; (2)
       rebase.missingCommitsCheck is a configuration option/variable, not a
       command-line flag, so 'flaggan' is misleading. Use 'alternativet' (or
       the established quoteless pattern) and quote the config name.
     - suggest-msgstr: "värde saknas för ”rebase.missingCommitsCheck”.
       Ignorerar."

  6. "override notes behavior for the range diff"
     - Severity: P2
     - description: Grammar/style: 'the range diff' is definite, so Swedish
       needs the definite form ('intervall-diffen' / 'range-diffen'); the
       compound 'anteckningar-beteende' is not normal Swedish compounding
       (should be 'anteckningsbeteende' or 'beteendet för anteckningar'). The
       feature name 'range-diff' is otherwise kept untranslated in this file
       (e.g. usage strings).
     - suggest-msgstr: "överstyr anteckningsbeteendet för range-diffen"

  7. "the revision range contains more than one tip commit"
     - Severity: P2
     - description: Style: native Swedish compounds are written as one word;
       'spets-incheckning' should be 'spetsincheckning'.
     - suggest-msgstr: "incheckningsintervallet innehåller fler än en
       spetsincheckning"

  8. "unknown object storage format '%s'"
     - Severity: P2
     - description: Terminology consistency: the compound term
       'objektlagringsformat' is used elsewhere in this same update (e.g. "ange
       objektlagringsformatet som ska användas", "annat objektlagringsformat").
       Here it is expanded to 'format för lagring av objekt'. Use the
       established compound.
     - suggest-msgstr: "okänt objektlagringsformat ”%s”"

  9. "unknown object storage format specified via %s: '%s'"
     - Severity: P2
     - description: Terminology consistency: use the established compound
       'objektlagringsformat' instead of the expanded phrase 'format för
       lagring av objekt'.
     - suggest-msgstr: "okänt objektlagringsformat angavs via %s: ”%s”"

  10. "unknown object storage format specified via command line: '%s'"
      - Severity: P2
      - description: Terminology consistency: use the established compound
        'objektlagringsformat' instead of the expanded phrase 'format för
        lagring av objekt'.
      - suggest-msgstr: "okänt objektlagringsformat angavs på kommandoraden:
        ”%s”"

  11. "unknown object storage format: '%s'"
      - Severity: P2
      - description: Terminology consistency: use the established compound
        'objektlagringsformat' instead of the expanded phrase 'format för
        lagring av objekt'.
      - suggest-msgstr: "okänt objektlagringsformat: ”%s”"

  12. "unknown ref storage format specified via %s: '%s'"
      - Severity: P2
      - description: Terminology consistency: the compound
        'referenslagringsformat' is used elsewhere in this update (e.g. "ange
        referenslagringsformatet ..."), but this entry expands it to 'format
        för lagring av referenser'. Use the established compound.
      - suggest-msgstr: "okänt referenslagringsformat angavs via %s: ”%s”"

  13. "unknown ref storage format specified via command line: '%s'"
      - Severity: P2
      - description: Terminology consistency: use the established compound
        'referenslagringsformat' instead of the expanded phrase 'format för
        lagring av referenser'.
      - suggest-msgstr: "okänt referenslagringsformat angavs på kommandoraden:
        ”%s”"

For full review details, see the report JSON file

