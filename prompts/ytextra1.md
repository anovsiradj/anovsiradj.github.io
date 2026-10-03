for js, its intentional for using jquery, also i want to upgrade it v4.
for build tool and bundling, i will use deno because it has builtin bundler and package manager.
that is mean, i want you to not use node or npm/pnpm/etc.

to avoid YouTube ToS because hiding the buttons/actions,
make it configurable and disabled by default.
that is mean i need options/config page.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

i have checked the extension in chrome.

your changes also effecting the button controls,
for example: if i increase zoom, it is also zoom the controbar.
that is wrong, i should be only change the player.

for frontend/browser/client js scripts, i want to keep using jquery (v4).
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

i have checked the extension in chrome,
the custom controls is not added.

options.js should use jquery too.
can you just bundling jquery to client.js and options.js with tree shaking?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

why you need to use esm.sh? there is no reason for it.

i have added jquery using `deno add npm:jquery`.
i have deleted `import_map.json`.

i also changed the CHANGE.md file.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
i have deleted the mod.ts file, no need for entry point.
where is the watch task in deno.json?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

bantu fix bug.

entah kenapa ketika sedang nonton video inputs kereset.
tapi ketika aku ubah salah satu input, value inputs kembali, tapi tidak update inputs.
contoh: tadi aku zoom jadi 2, tiba2 tereset jadi satu, ketika aku rotate, zoom kembali jadi 2, tpai input tetap 1.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
di options.html ada toggle Hide YouTube UI elements rename itu jadi `YouTube Toggle Controls`.
aku ingin fungsinya diubah supaya setiap builtin controls bisa di toggle hide/show.

jadi kurang lebih konsepnya seperti ini:
- kalo toggle controls on, bisa menentukan hide/show setiap controls.
- kalo toggle controls off, fitur hide setiap controls disabled.

untuk menunjang itu, barusan aku bikin file `config.js`.

interogate me until you have 100% confident about what I actually want, not what I think I should want.
When in doubt, prompt it out.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

rename "YouTube Toggle Controls" jadi "Hide Builtin Controls", karena lebih make sense.