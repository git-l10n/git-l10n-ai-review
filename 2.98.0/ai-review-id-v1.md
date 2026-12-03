🔍 Review Report

  - Review score: 96/100
  - Total entries: 120
  - Perfect (no issue): 107
  - With issues: 13

  - Critical (P0): 0
  - Major (P1): 2
  - Minor (P2): 11

  - Applied file: po/review-output.json
  - Report JSON: po/review-result.json

⚠️ Issues (P0/P1/P2)

  1. "git history split <commit> [--dry-run] [--update-refs=(branches|head)]
       [--[no-]gpg-sign[=<key-id>]] [--] [<pathspec>...]"
     - Severity: P1
     - description: Corrupted option syntax: '[--[no-gpg-sign[=<id kunci>]]' is
       missing the closing bracket of 'no-]'; it must remain
       '[--[no-]gpg-sign[=<id kunci>]]' as in the source.
     - suggest-msgstr: "git history split <komit> [--dry-run]
       [--update-refs=(branches|head)] [--[no-]gpg-sign[=<id kunci>]] [--]
       [<spek jalur>...]"

  2. "the revision range contains more than one tip commit"
     - Severity: P1
     - description: Meaning altered: 'more than one' (lebih dari satu) was
       translated as 'satu atau lebih' (one or more).
     - suggest-msgstr: "rentang revisi berisi lebih dari satu komit ujung"

  3. " ... and %d more.\\n"
     - Severity: P2
     - description: Missing leading space: the msgid starts with a space (" ...
       and"), but the translation starts with "...".
     - msgid-plural: " ... and %d more.\\n"
     - suggest-msgstr: [0]=" ... dan %d lagi.\\n", [1]=" ... dan %d lagi.\\n"

  4. "Checking connectivity (%d object)"
     - Severity: P2
     - description: Spelling error: 'Memerika' should be 'Memeriksa' (compare
       'pemeriksaan konektivitas' used elsewhere).
     - msgid-plural: "Checking connectivity (%d objects)"
     - suggest-msgstr: [0]="Memeriksa konektivitas (%d objek)", [1]="Memeriksa
       konektivitas (%d objek)"

  5. "You're on a case-insensitive filesystem, and the remote you are\\ntrying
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
     - description: Grammar/readability: 'yang dimana' is nonstandard (use
       'yang mana' or 'di mana'); 'remote ... ada referensi' should be '...
       memiliki referensi'; 'pada disk' -> 'di disk'; brand must be
       capitalized: 'selain git' -> 'selain Git'.
     - suggest-msgstr: "Anda berada pada sistem berkas yang tidak peka huruf
       besar/kecil, dan\\nremote yang Anda coba ambil memiliki referensi yang
       hanya berbeda pada\\nhuruf besar/kecil. Tidak mungkin menyimpan
       referensi tersebut dengan\\nbackend 'files'. Anda dapat menerima keadaan
       ini, yang mana berarti Anda\\ntidak akan bisa menyimpan semua referensi
       remote di disk. Atau, Anda dapat\\nmemigrasikan repositori Anda agar
       menggunakan backend 'reftable' dengan\\nperintah:\\n\\n    git refs
       migrate --ref-storage-format=reftable\\n\\nPerlu diingat bahwa belum
       semua implementasi Git mendukung format baru ini.\\nJadi, jika Anda
       menggunakan alat selain Git untuk mengakses repositori ini,\\nmigrasi ke
       reftable bisa jadi bukan pilihan bagi Anda.\\n"

  6. "ignoring rev-list options that would change how the range is walked"
     - Severity: P2
     - description: 'dilangkahi' means 'stepped over/skipped'; walking a
       revision range should be 'ditelusuri'.
     - suggest-msgstr: "mengabaikan opsi rev-list yang akan mengubah cara
       rentang ditelusuri"

  7. "invalid argument to %s"
     - Severity: P2
     - description: 'kepada' is used for people; for an argument passed to an
       option, 'untuk' is more natural.
     - suggest-msgstr: "argumen tidak valid untuk %s"

  8. "invalid argument to --follow: '%s'"
     - Severity: P2
     - description: 'kepada' is used for people; 'untuk' is more natural here.
     - suggest-msgstr: "argumen tidak valid untuk --follow: '%s'"

  9. "invalid regex given to -I: '%s'"
     - Severity: P2
     - description: 'diberikan kepada' is used for people; 'diberikan untuk' is
       more natural.
     - suggest-msgstr: "regex tidak valid diberikan untuk -I: '%s'"

  10. "missing %s object %s"
      - Severity: P2
      - description: 'kehilangan' means 'to lose/losing', which reads
        incorrectly for 'missing'. Use 'hilang' or 'tidak ditemukan'.
      - suggest-msgstr: "objek %s %s hilang"

  11. "override notes behavior for the range diff"
      - Severity: P2
      - description: 'kelakuan' is colloquial and carries a negative
        connotation; 'perilaku' is the neutral term for 'behavior'.
      - suggest-msgstr: "timpa perilaku catatan untuk diff rentang"

  12. "rename a reference"
      - Severity: P2
      - description: Capitalization inconsistent with sibling option
        descriptions, which start lowercase (e.g. 'buat sebuah referensi baru',
        'hapus sebuah referensi').
      - suggest-msgstr: "namai ulang sebuah referensi"

  13. "too many nested lazy fetches (%d); is a promisor remote pointing at the
        repository itself?"
      - Severity: P2
      - description: 'nested' is omitted (should be 'bersarang'); 'promisor'
        rendered as 'pejanji' is unclear for this Git term, better kept as
        'promisor'.
      - suggest-msgstr: "terlalu banyak pengambilan lazy bersarang (%d); apakah
        remote promisor menunjuk pada repositori itu sendiri?"

For full review details, see the report JSON file

