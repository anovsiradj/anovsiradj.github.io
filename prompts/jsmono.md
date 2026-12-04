bantu adjust `./pkgs/*/` supaya semua penamaan package harus dengan namespace `@jeemce/{package}`

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
barusan aku coba `pnpm --filter @jeemce/vue-elfinder dev`, terjadi error:
```
Scope: all 12 workspace projects
Packages are hard linked from the content-addressable store to the virtual store.
  Content-addressable store is at: C:\Users\anovs\AppData\Local\pnpm\store\v11
  Virtual store is at:             node_modules/.pnpm
pkgs/vue-jui                             | [WARN] deprecated eslint@8.57.1
Progress: resolved 0, reused 649, downloaded 18, added 0
Error: ERR_PNPM_NO_MATCHING_VERSION

  × installing dependencies
  ╰─▶ Failed to resolve dependency tree: No matching version found for leaflet@^2.0.0 while fetching it from https://
      registry.npmjs.org/
  help: The latest release of leaflet is "1.9.4".

        Other releases are:
          * alpha: 2.0.0-alpha.1
          * beta: 1.8.0-beta.3

        If you need the full list of all 48 published versions run "pnpm view leaflet versions".
```

btw leaflet ada rilis baru v2, tapi masih alpha, aku tetap ingin pakai versi 2, tidak ingin downgrade v1.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
setelah aku pikir2, dari semua package, yang bisa didebug cuma vue-elfinder (script `dev` dan `dev:backend`).

jadi yang aku maksud "debug di browser" adalah:
- bisa aku bisa lihat output package langsung di browser
- bisa aku bisa interaksi dengan package tanpa harus bikin app sebagai wadah widget
- ada hot reload

maka dari itu, aku ingin di masing2 package.json ada script dengan nama `watch` (pada dasarnya istilah ini sama dengan `dev`),
ketika dijalankan, fungsinya adalah seperti yang kuinginkan (debug di browser).
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

for `vue-datatables has no source code` so you havent read the source code completely?
jangan berasumsi tanpa bukti, i have update `AGENTS.md` for this behavior.

for `Plan marked "COMPLETE" but not actually done` perlu di eskalasi dan di eksekusi.


for `No TypeScript types` what types and which pkgs?

for `React packages in README don't appear to exist` setuju.

for `Inconsistent tooling` setuju, aku tetapkan untuk pakai vitest dan Playwright.

catat & simpan dulu sebagai planning di `/home/anoop/works/jsmono/.agents/works/002.md`.
jangan eksekusi, aku tinjau dulu, lalu diskusi lagi.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

for `vue-datatables` tetap curator-only gak perlu wrapper.
for `React packages` yes.
for JSR pake `publish` field di `package.json`.
for `Urutan prioritas P2` you decide, aku percayakan padamu.
