🔍 Review Report

  - Review score: 92/100
  - Total entries: 166
  - Perfect (no issue): 134
  - With issues: 32

  - Critical (score 0): 2
  - Major (score 1): 6
  - Minor (score 2): 24

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (score < 3)

    1. "--drop-filtered only supports --filter=blob:limit=<n> for now"
       - score: 0
       - description: Technical integrity: the source option syntax contains
         'limit=<n>' but the translation drops the '=' sign, which changes the
         valid command syntax.
       - suggest-msgstr: "--drop-filtered hanya mendukung --filter=blob:limit=<n>
         untuk saat ini"

    2. "git refs delete [--message=<reason>] [--no-deref] <ref> [<old-value>]"
       - score: 0
       - description: Technical integrity: the closing ']' after <reason> is
         missing, so the usage synopsis becomes syntactically incorrect.
       - suggest-msgstr: "git refs delete [--message=<alasan>] [--no-deref]
         <referensi> [<nilai lama>]"

    3. "'%s' is not a valid push target"
       - score: 1
       - description: Accuracy: 'push target' is mistranslated as 'istilah'
         (term). It should refer to a push target.
       - suggest-msgstr: "'%s' bukan target push yang valid"

    4. "Auto-creating promisor remote '%s' for URL '%s'\\n"
       - score: 1
       - description: Accuracy: 'for URL' is rendered as 'dari remote' (from
         remote). The URL placeholder is also misrepresented as a remote.
       - suggest-msgstr: "Membuat otomatis remote pejanji '%s' untuk URL '%s'\\n"

    5. "If you meant to check out a remote tracking branch on <remote>,\\nyou can
       do so by fully qualifying the name with the --track option:\\n\\n    git
       %s --track <remote>/%s\\n\\nIf you'd like to always have checkouts of an
       ambiguous name prefer\\none remote, e.g. the 'origin' remote, consider
       setting\\ncheckout.defaultRemote=origin in your config."
       - score: 1
       - description: Accuracy: adds 'seperti 'origin'' and '<nama>' examples not
         present in the source, and the second sentence does not faithfully
         render 'prefer one remote'.
       - suggest-msgstr: "Jika maksud Anda untuk meng-check out cabang pelacak
         remote pada <remote>,\\nAnda bisa melakukannya dengan menyebutkan nama
         secara lengkap menggunakan opsi\\n--track:\\n\\n    git %s --track
         <remote>/%s\\n\\nJika Anda ingin checkout nama yang ambigu selalu
         memilih satu remote,\\nseperti remote 'origin', pertimbangkan untuk
         menyetel\\ncheckout.defaultRemote=origin di konfigurasi Anda"

    6. "No 'Subject:' line in '%s'\\n"
       - score: 1
       - description: Special-character/accuracy: the closing single quote around
         '%s' is missing before the newline, so the translated string no longer
         mirrors the source quoting.
       - suggest-msgstr: "Tidak ada baris 'Subject:' di '%s'\\n"

    7. "cannot delete reference with null old object ID"
       - score: 1
       - description: Accuracy: 'reference' is missing; the translation says
         'object' instead of 'reference'.
       - suggest-msgstr: "tidak dapat menghapus referensi dengan ID objek lama
         null"

    8. "tree has duplicate entries for '%s'"
       - score: 1
       - description: Typo: 'memliliki' should be 'memiliki'.
       - suggest-msgstr: "pohon memiliki entri ganda untuk '%s'"

    9. "  (use \\\"git pull %s %s\\\" if you want to integrate the remote branch
       with yours)\\n"
       - score: 2
       - description: Grammar/fluency: 'pada milik Anda' is awkward and does not
         convey 'with yours' naturally.
       - suggest-msgstr: "  (gunakan \\\"git pull %s %s\\\" jika Anda ingin
         mengintegrasikan cabang remote\\n   dengan cabang Anda)\\n"

    10. "  (use \\\"git pull %s %s\\\" to update your local branch)\\n"
        - score: 2
        - description: Grammar: after 'untuk' the verb should be in infinitive
          form 'memperbarui', not imperative 'perbarui'.
        - suggest-msgstr: "  (gunakan \\\"git pull %s %s\\\" untuk memperbarui
          cabang lokal Anda)\\n"

    11. "If you need a replacement:\\n\\n- Read
          https://git-scm.com/docs/BreakingChanges.html.\\n\\n- Check what others
          on the mailing list suggest as a replacement:\\n
          https://lore.kernel.org/git/?q=%s\\n\\n- Send an email to
          <git@vger.kernel.org> asking for help, only if\\n  suggestions by
          others do not work for you.\\n\\n"
        - score: 2
        - description: Terminology/fluency: 'mailing list' is rendered as
          informal 'milis'; 'do not work' as 'tidak bekerja' is overly literal.
        - suggest-msgstr: "Jika Anda butuh pengganti:\\n\\n- Baca
          https://git-scm.com/docs/BreakingChanges.html.\\n\\n- Periksa apa yang
          orang lain di daftar surel sarankan sebagai pengganti:\\n
          https://lore.kernel.org/git/?q=%s\\n\\n- Kirim email ke
          <git@vger.kernel.org> untuk meminta bantuan, hanya jika\\n  saran dari
          orang lain tidak berhasil untuk Anda.\\n\\n"

    12. "Skipping '%s' (branch.%s.deleteMerged is false)\\n"
        - score: 2
        - description: Accuracy: the verb 'is' before 'false' is omitted, making
          the message less grammatical.
        - suggest-msgstr: "Lewati '%s' (branch.%s.deleteMerged adalah false)\\n"

    13. "Would delete branch %s (was %s).\\n"
        - score: 2
        - description: Accuracy: 'was' here means the previous value, not 'i.e.';
          'yaitu' changes the meaning.
        - suggest-msgstr: "Akan menghapus cabang %s (sebelumnya %s).\\n"

    14. "Would delete remote-tracking branch %s (was %s).\\n"
        - score: 2
        - description: Accuracy: 'was' here means the previous value, not 'i.e.';
          'yaitu' changes the meaning.
        - suggest-msgstr: "Akan menghapus cabang pelacak remote %s (sebelumnya
          %s).\\n"

    15. "add conflict-resolved tracked files"
        - score: 2
        - description: Grammar: the adjective phrase is unclear; the intended
          meaning is tracked files whose conflicts are resolved.
        - suggest-msgstr: "tambahkan berkas terlacak yang konfliknya telah
          terselesaikan"

    16. "allow unsafe mark commands from the stream"
        - score: 2
        - description: Terminology: 'stream' in fast-import context should be
          'aliran' or kept as 'stream', not 'arus' (current).
        - suggest-msgstr: "perbolehkan perintah tanda tidak aman dari aliran"

    17. "could not read bad term from file '%s'"
        - score: 2
        - description: Terminology: in bisect context the 'bad' term should be
          'buruk', not colloquial 'jelek'.
        - suggest-msgstr: "tidak dapat membaca istilah buruk dari berkas '%s'"

    18. "could not read good term from file '%s'"
        - score: 2
        - description: Terminology: in bisect context the 'good' term should be
          'baik', not 'bagus'.
        - suggest-msgstr: "tidak dapat membaca istilah baik dari berkas '%s'"

    19. "disable the output shown by --stats"
        - score: 2
        - description: Typo: 'keluarang' should be 'keluaran'.
        - suggest-msgstr: "matikan keluaran yang diperlihatkan oleh --stats"

    20. "dropping this commit would overwrite local changes; aborting"
        - score: 2
        - description: Typo: 'loka' should be 'lokal'.
        - suggest-msgstr: "menjatuhkan komit ini akan menimpa perubahan lokal;
          batalkan"

    21. "force updating modified existing branches"
        - score: 2
        - description: Grammar: the word order is awkward; the option forces
          updates of existing branches that have been modified.
        - suggest-msgstr: "paksa pembaruan cabang yang sudah ada yang telah
          diubah"

    22. "git bisect start [--term-(bad|new)=<term-new>
          --term-(good|old)=<term-old>]\\n                 [--no-checkout]
          [--first-parent] [--reset-when-found[=<where>]] [<bad> [<good>...]]
          [--] [<pathspec>...]"
        - score: 2
        - description: Terminology: in bisect context 'bad'/'good' should be
          'buruk'/'baik', not colloquial 'jelek'/'bagus'; 'pathspec' is usually
          kept as a technical term rather than 'spek jalur'.
        - suggest-msgstr: "git bisect start [--term-(bad|new)=<istilah baru>
          --term-(good|old)=<istilah lama>]\\n                 [--no-checkout]
          [--first-parent] [--reset-when-found[=<dimana>]] [<buruk> [<baik>...]]
          [--] [<pathspec>...]"

    23. "merge of %s onto %s failed"
        - score: 2
        - description: Accuracy/preposition: 'onto' should be rendered as 'ke'
          (onto) rather than 'pada' (on/at).
        - suggest-msgstr: "penggabungan %s ke %s gagal"

    24. "must supply valid remote when using remote-object-info"
        - score: 2
        - description: Grammar: 'suplai' is a noun; the verb form 'menyediakan'
          or 'memberikan' is required after 'harus'.
        - suggest-msgstr: "harus menyediakan remote valid ketika menggunakan
          remote-object-info"

    25. "not a valid object name '%s'"
        - score: 2
        - description: Consistency: the source has no colon after 'name'; adding
          ':' in the translation diverges from the original wording and from
          similar error messages.
        - suggest-msgstr: "bukan nama objek valid '%s'"

    26. "object database transaction already pending"
        - score: 2
        - description: Accuracy: 'pending' means waiting/queued; 'sedang
          ditunggu' (being waited for) changes the meaning.
        - suggest-msgstr: "transaksi basis data objek sudah tertunda"

    27. "object-info capability is not enabled on the server"
        - score: 2
        - description: Terminology: 'server' is commonly left as 'server' in
          Indonesian technical texts; 'peladen' is overly formal and unfamiliar.
        - suggest-msgstr: "kemampuan object-info tidak diaktifkan pada server"

    28. "object-info requires protocol v2"
        - score: 2
        - description: Register: 'butuh' is colloquial; 'memerlukan' matches the
          formal tone of other Git error messages.
        - suggest-msgstr: "object-info memerlukan protokol v2"

    29. "object-info: object %s has invalid type '%s'"
        - score: 2
        - description: Grammar: 'bertipe tidak valid' is awkward; use a verb
          phrase to clarify possession of an invalid type.
        - suggest-msgstr: "object-info: objek %s memiliki tipe tidak valid '%s'"

    30. "require a terminating 'done' command"
        - score: 2
        - description: Register: 'butuh' is colloquial; 'memerlukan' is preferred
          in technical documentation.
        - suggest-msgstr: "memerlukan perintah pengakhir 'done'"

    31. "specify the reference format to convert to"
        - score: 2
        - description: Terminology: 'rincikan' means to detail, while 'tentukan'
          better conveys 'specify'.
        - suggest-msgstr: "tentukan format referensi untuk dikonversi"

    32. "the following paths still have conflict markers:\\n%s"
        - score: 2
        - description: Consistency: the source begins with a lowercase letter;
          capitalizing 'Jalur' makes the message inconsistent with surrounding UI
          strings.
        - suggest-msgstr: "jalur berikut masih ada penanda konflik:\\n%s"

For full review details, see the report JSON file

