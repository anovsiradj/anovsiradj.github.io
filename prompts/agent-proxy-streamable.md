walk through each file and what should be implemented next.

the purposes of this project:
- run server
- proxy usage route format `/{agent}/v1/{...segments}`
- the route `{...segments}` is accept openapi-compatible-v1
- i have install related packages for the proxy it to works
- loggings

---

help turn this into a concrete implementation plan and build the actual proxy flow,
save planning & checklist to `.agents/works/001.md`.

after some thought,
the route format is `/{agent}/v1/{...segments}`,
because i think `{model}` is a payload.

---

you said "The test is now real, but it still uses a local test server rather than the public NVIDIA API",
what are you talking about, of source the test MUST local,
this project is TO "proxy public NVIDIA API and others".

i have added TypeConfigDebug, use it for testing, dont hardcode.
as you aready known, i put the API key on `./configSecrets.ts`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

sebenarnya proyek ini dibikin bukan hanya khusus opencode,
tapi juga untuk dsh <https://github.com/deepseek-ai/deepseek-harness> dan agent tool lainnya (codex,copilot,etc).

salah satu masalahnya,
banyak coding agent yang gak support non-stream/SSE,
karena kebanyakan cuma support stream/SSE.

bantu ubah adjust main_test supaya tidak mocking.

bantu ubah nama task di `deno.json`:
- hapus task dev, penamaan tidak sesuai dengan fungsi.
- create task dengan nama "app", untuk menjalankan local proxy.
- create task dengan nama "cli", untuk debug dan ngetes local proxy supaya bisa chat secara langsung.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
di main_test jangan hardcode, pakai debug object dari `config.ts`.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
kasih timeout ke remote agent, supaya 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
barusan aku adjust beberapa files, bantu komit git.
sebelum itu, lakukan pengecekan ulang, pastikan tidak ada yang terlewatkan.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

untuk "catat", rencanaku akan itu akan digunakan sebagai toggle untuk logging input/output.
aku berencana untuk logging akan pakai sqlite.

untuk `cli.ts` yang masih fallback, sudah aku edited.

untuk `main.ts` gak perlu fallback, kan sudah ada `configDefaults.ts` yang tidak pernah kosong,
alasanku kenapa `types.ts` dibikin nullable, supaya di `configDefaults.ts` tidak perlu setting ulang semua.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
aku changed beberapa files:
- "catat" diubah "is_save_chat" buatkan fungsi placeholder for the future.
- bantu rename `main.ts` jadi `app.ts`, gak perlu ada `main.ts`
- aku nambah `modelsConfigs`, tujuannya shared config berdasarkan key yang berupa string regexp.

bantu garap.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

btw kenapa di `app.ts:174` pakai regexp?
isnt it just simply to foward it.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

disederhanakan aja, di trim/split.

aku ingin `cli.ts` tidak hanya untuk debug chat,
tapi bisa digunakan untuk lainnya (modules).
gambarannya kurang lebih seperti ini:
- `deno task cli chat` untuk debug chat bisa menentukan argumen untuk agent/model dan message
- `deno task cli model:list` untuk mendapatkan model list
- `deno task cli model:info`

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

untuk arguments jangan manual, sudah builtin di deno,
cek docs `https://docs.deno.com/api/deno/runtime/`.

kamu perlu eksekusi tests juga, kalo ada penyesuaian tinggal ditambahkan.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

for `configSecrets.ts` kan sudah di ignore,
why you assume it will be commited? doesnt make sense.

for `deno.json` remove outdated info from readme, tell to see `deno.json` directly.

for `dapat membuat maintenance sulit jika berkembang` i dont care about best practices.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
