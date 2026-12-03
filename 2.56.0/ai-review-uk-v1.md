🔍 Review Report

  - Review score: 98/100
  - Total entries: 177
  - Perfect (no issue): 167
  - With issues: 10

  - Critical (score 0): 0
  - Major (score 1): 1
  - Minor (score 2): 9

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (score < 3)

    1. "could not spawn pack-objects"
       - score: 1
       - description: Semantic error: "spawn" (launch a child process) is
         mistranslated as "розмножити" (to multiply/breed). "не вдалося
         розмножити pack-objects" is nonsensical; suggest "не вдалося запустити
         pack-objects". Note: mirrors a pre-existing error ("Could not spawn
         pack-objects" → "Не вдалося розмножити об’єкти пакунків"), so all spawn
         entries should be fixed together.
       - suggest-msgstr: "не вдалося запустити pack-objects"

    2. "--dry-run only takes effect with --drop-filtered"
       - score: 2
       - description: Semantic softening: "--dry-run only takes effect with
         --drop-filtered" is a die() error (builtin/repack.c), but "має сенс
         тільки з" renders it as advice ("only makes sense with"). Suggest a
         factual wording: "--dry-run діє лише разом із --drop-filtered".
       - suggest-msgstr: "--dry-run діє лише разом із --drop-filtered"

    3. "If you need a replacement:\\n\\n- Read
       https://git-scm.com/docs/BreakingChanges.html.\\n\\n- Check what others
       on the mailing list suggest as a replacement:\\n
       https://lore.kernel.org/git/?q=%s\\n\\n- Send an email to
       <git@vger.kernel.org> asking for help, only if\\n  suggestions by others
       do not work for you.\\n\\n"
       - score: 2
       - description: Grammar error: "надішліть електронного листа" uses animate
         accusative for the inanimate noun "лист"; correct form is "надішліть
         електронний лист".
       - suggest-msgstr: "Якщо вам потрібна заміна:\\n\\n- прочитайте
         https://git-scm.com/docs/BreakingChanges.html.\\n\\n- перевірте, що інші
         пропонують як заміну у розсилці:\\n
         https://lore.kernel.org/git/?q=%s\\n\\n- надішліть електронний лист на
         адресу <git@vger.kernel.org> з проханням про допомогу, лише якщо\\n
         пропозиції інших вам не підходять.\\n\\n"

    4. "You are in the middle of an am session -- cannot amend."
       - score: 2
       - description: Terminology inconsistency: "am session" is rendered "сесії
         am", while the established translation in this file uses "am сеансу"
         (e.g. "You are in the middle of an am session." → "Ви всередині am
         сеансу.", "cannot switch branch in the middle of an am session" → "під
         час am сеансу"). Suggest aligning with "am сеансу".
       - suggest-msgstr: "Ви перебуваєте в процесі am сеансу -- неможливо внести
         зміни."

    5. "cannot do a partial commit during an am session."
       - score: 2
       - description: Terminology inconsistency: "am session" rendered as "сесії
         am"; the file-wide convention is "am сеансу" (see pre-existing entries).
         Suggest "під час am сеансу".
       - suggest-msgstr: "неможливо зробити частковий коміт під час am сеансу."

    6. "could not dup helper output fd"
       - score: 2
       - description: Consistency issue: "dup" is rendered "скопіювати", but the
         established convention in this file is "продублювати" ("не вдалося
         продублювати stdout", "не вдалося продублювати дескриптор пакунка").
       - suggest-msgstr: "не вдалося продублювати дескриптор файлу виводу
         помічника"

    7. "dropping this commit would overwrite local changes; aborting"
       - score: 2
       - description: Modality: "would overwrite" is a conditional (the commit is
         NOT dropped), but the translation uses future tense "перезапише". The
         same batch renders "Would delete branch" correctly with the conditional
         "Було б видалено"; suggest "перезаписало б".
       - suggest-msgstr: "відкидання цього коміту перезаписало б локальні зміни;
         переривання"

    8. "git imap-send [-v] [-q] [--[no-]curl] [--[no-]draft] [(--folder|-f)
       <folder>] < <mbox>"
       - score: 2
       - description: Domain terminology error: the IMAP option '--folder'/'-f'
         specifies the mailbox folder on the IMAP server, not a filesystem
         directory; '<директорія>' is misleading. Suggest '<тека>' (Ukrainian
         mail-folder term). Note: this mirrors the pre-existing rendering of the
         old usage line, so both should be fixed together.
       - suggest-msgstr: "git imap-send [-v] [-q] [--[no-]curl] [--[no-]draft]
         [(--folder|-f) <тека>] < <mbox>"

    9. "object database transaction already pending"
       - score: 2
       - description: Semantic inaccuracy: "object database transaction already
         pending" (odb/transaction.c) means a transaction is already open/in
         progress, but "уже очікує виконання" (already awaits execution) suggests
         it is queued and not started. Suggest "транзакція бази даних обʼєктів
         уже виконується".
       - suggest-msgstr: "транзакція бази даних обʼєктів уже виконується"

    10. "object-info: unrequested 'size' attribute"
        - score: 2
        - description: Internal inconsistency: the sibling entries "unrequested
          'size' attribute" and "unrequested 'type' attribute" render the same
          word "unrequested" differently ("незапитаний" vs "незапитуваний").
          Suggest unifying on "незапитуваний" (passive of "запитувати", closer to
          "not requested") for both entries.
        - suggest-msgstr: "object-info: незапитуваний атрибут \\\"size\\\""

For full review details, see the report JSON file
