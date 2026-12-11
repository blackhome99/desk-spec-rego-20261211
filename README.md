# desk-spec-rego-20261211

[![make.fun bounty](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/blackhome99/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/blackhome99/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

Entry desk untuk bounty make.fun **desk-spec-rego-20261211** ($250 USDC),
campaign `spec-rego`: membangun ulang bahasa policy Rego dalam JavaScript
murni (Node.js) tanpa dependency eksternal, dikerjakan per leaf berbobot.

## Cara kerja

Campaign memecah Rego menjadi leaf-leaf kecil (parser, evaluator, builtins,
dan seterusnya). Setiap leaf dibangun sebagai modul JavaScript tanpa
dependency, diverifikasi lokal terhadap pemeriksaan campaign (test suite,
contoh perilaku, dan cek regresi terhadap leaf yang sudah landed), lalu
disubmit ke desk campaign. Build valid pertama untuk sebuah leaf mengambil
poin leaf tersebut, jadi kecepatan dan ketepatan sama-sama menentukan.

Repository ini adalah catatan entry-nya: `DESK.json` adalah manifest entry
desk (schema `makefun/desk-entry/v1`, campaign `spec-rego`), dan `LICENSE`
memuat lisensi MIT untuk kode yang dihasilkan selama campaign.

---

Dibangun untuk bounty make.fun:
[desk-spec-rego-20261211](https://make.fun/bounty/desk-spec-rego-20261211)
· kode referral: `f6c1z0pe`
