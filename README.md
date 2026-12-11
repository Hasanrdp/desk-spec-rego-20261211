# Rego di JavaScript — entri ronde desk 11 Desember 2026

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/Hasanrdp/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/Hasanrdp/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

Repo ini adalah entri untuk ronde desk make.fun `desk-spec-rego-20261211`,
yang berjalan 11–18 Desember 2026 dengan total hadiah $250 untuk 50 tempat.

Kampanye `spec-rego` membangun ulang Rego — bahasa policy dari Open Policy
Agent — dalam JavaScript polos tanpa dependensi, mengikuti desain yang
diterbitkan rumah: `DESIGN.md` dan `design/dag.json` di repo kampanye
memecah pekerjaan menjadi daun-daun (leaf), masing-masing dengan bobot,
daun induk, dan berkasnya sendiri.

Entri ini sendiri tidak membawa pekerjaan. Satu berkas `DESK.json` di root
menyebut nama kampanye yang diikuti, berdampingan dengan README ini,
`LICENSE`, dan berkas kepemilikan `.makefun/owner.json`. Poin datang dari
daun desain yang dikreditkan desk kampanye selama ronde terbuka: setiap
daun dibangun sebagai satu kiriman berkas daun itu, diperiksa desk pada
kasus tersembunyi terhadap hasil OPA v1.23.0, tanpa regresi pada kasus yang
sudah lulus, dan melewati gerbang kualitas kode. Bangunan valid pertama
dari tiap daun mengambil bobot daun itu sebagai poin.

## Isi repo

- `DESK.json` — penanda entri, menyebut skema `makefun/desk-entry/v1`
  dan kampanye `spec-rego`.
- `LICENSE` — lisensi MIT untuk repo ini.
- `.makefun/owner.json` — dompet payout yang membuktikan repo ini milik
  akun peserta.

## Cara kerja ronde

1. Masuk ronde dengan entri satu berkas ini.
2. Pilih daun dari `design/dag.json` yang semua induknya sudah mendarat.
3. Bangun daun itu di atas head terbaru repo kampanye, hanya menyentuh
   berkas milik daun tersebut dan inti bersama yang diizinkan desain.
4. Uji lokal memakai contoh publik repo kampanye sebelum mengirim.
5. Kirim berkas daun itu ke desk; kredit pertama yang valid mengambil
   bobotnya, dan poin itulah yang menentukan peringkat ronde ini.
