first of all, you have to understand that we talking about yii2 not yii3.

docs you used is yii3, not yii2:
- <https://yiisoft.github.io/docs/guide/structure/module.html>

yii2 docs is at
- <https://www.yiiframework.com/doc/guide/2.0/en>

for promoting `src` folder is aku sangat setuju.

for `Pattern: Domain Object + Repository Interface + Service` terlalu abstract.
terutama `Domain Object` dan `Repository Interface`, padahal aku ingin mengutamakan simplicity.
bentuk simplicity yg kuinginkan adalah explicitly,
yaitu `Active Record / Query Builder / RawSQL` dan `Service`.

perihal `Repository Interface` itu adalah konsep yg dipromosikan oleh yii3.

for `Modules as Application Boundaries` as "super module", aku sangat setuju.
yang mana merupakan fitur builtin yii2,
tapi mereka juga menyediakan konsep berbeda dengan adanya template advanced.

overall menurutku pendapatmu sudah oke,
tapi perlu membedakan antara yii2 dengan yii3.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
i was thinking, untuk generalize the folder structures yang sering digunakan pada umumnya.
salah satunya adalah penggunaan folder `./src/` dan `./app/`.

yg membedakan antara src dan app:
- src untuk non php files
- app untuk framework dan php files

contoh isi folder app:
- modules
- models
- services
- controllers
- views
- dst

contoh isi folder src:
- migrations
- assets (js/css/media)
- files
- dst

alasan kenapa js/css taruh src/assets,
karena files itu direct use atau build.
contoh yg perlu build ketika pakai vue,react,etc.
contoh yg direct yaitu yg langsung di panggil di browser `<script>` atau `<link stylesheet>`.

untuk folder config, tetap di root folder, supaya mudah diakses.

untuk folder web, sebaiknya rename jadi `public` seperti yg sering digunakan pada umumnya.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
for `The one thing I'd push back on: src` yes and no.

aku tata ulang penjelasanku untuk folder src dan folder app.
- app untuk framework
- src untuk selain framework

untuk folder resources, aku gak setuju.
karena yg pake itu hanya laravel dan tidak pada umumnya.

untuk folder migrations, alasanku kenapa bukan didalam folder app,
karena itu digunakan sebagai skema untuk app, yg mana perlu dieksekusi dulu supaya benar2 jadi db.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ada beberapa hal lagi yg menjadi concerns ku:
- folder upload/backup
- folder tests

untuk folder tests, bisa taruh src juga.
untuk folder upload/backup bisa ditaruh di `./runtime/`.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
okay, aku setuju saranmu untuk upload/backup dan tests.
overall menurutku sudah oke semua, kalo dari mu?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
karena kita sudah sepakat,
aku ingin kamu bikin Software Requirements Specification (SRS) untuk app template/skeleton/scaffold
(seperti `yiisoft/yii2-app-basic` atau `yiisoft/yii2-app-advanced`),
sesuai hasil diskusikan kita.

beri nama `anovsiradj/yii2-new`,
bikin SRS dalam bentuk file markdown.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
aku lupa 1 hal ini: file `.env`,
tapi ternyata sudah kamu cantumkan di SRS.

aku ingin ganti penamaan template file `.env.example` menjadi `stub.env`.
untuk penamaan constants harus sesuai <https://www.yiiframework.com/doc/guide/2.0/en/concept-configurations#environment-constants>
- `APP_ENV` untuk `YII_ENV`
- `APP_DEBUG` untuk `YII_DEBUG`
- `APP_URL`
- `APP_CODE`
- `APP_NAME`

aku setuju untuk vars db di `.env`, tapi harus dipecah secara explicit:
- DB_USERNAME
- DB_PASSWORD
- DB_HOST
- DB_PORT
- DB_NAME|DB_DBNAME|DB_DATABASE. sengaja support multiple, karena aku sering lupa.
- DB_DSN="mysql:host=${DB_HOST};dbname=${DB_DBNAME}"

untuk package dotenv, wajib pakai `symfony/dotenv`.

untuk namespace, aku tidak ingin ada pascalcase kecuali file/name class tersebut.
misal `App\Module\Controllers\HomeController` seharusnya `app\module\controllers\HomeController`.
hal ini berlaku kesemua namespace.

1 hal lagi, yg wajib bagiku `symfony/var-dumper` bukan sebagai dev dep, tapi dep utama.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
for `A1. Bootstrap ordering is broken (§3.5 vs §3.6)` no you wrong, sudah aku buktikan langsung dari blank app template.

di `yii2-app-advanced` (backend/web/index.php):
```php
<?php

declare(strict_types=1);

defined('YII_DEBUG') or define('YII_DEBUG', true);
defined('YII_ENV') or define('YII_ENV', 'dev');

require __DIR__ . '/../../vendor/autoload.php';
require __DIR__ . '/../../vendor/yiisoft/yii2/Yii.php';
require __DIR__ . '/../../common/config/bootstrap.php';
require __DIR__ . '/../config/bootstrap.php';

$config = yii\helpers\ArrayHelper::merge(
    require __DIR__ . '/../../common/config/main.php',
    require __DIR__ . '/../../common/config/main-local.php',
    require __DIR__ . '/../config/main.php',
    require __DIR__ . '/../config/main-local.php',
);

(new yii\web\Application($config))->run();
```

di `yii2-app-basic` (web/index.php):
```php
<?php

declare(strict_types=1);

// comment out the following two lines when deployed to production
defined('YII_DEBUG') or define('YII_DEBUG', true);
defined('YII_ENV') or define('YII_ENV', 'dev');

require __DIR__ . '/../vendor/autoload.php';
require __DIR__ . '/../vendor/yiisoft/yii2/Yii.php';

$config = require __DIR__ . '/../config/web.php';

(new yii\web\Application($config))->run();
```

for `A2. DSN fallback misses the dbname= (empty at end) case` you wrong, no need it.
karena vars env berada dalam 1 file, kan tinggal disesuaikan oleh, dan itu urusan developer, contohnya:
```env
// skenario 1
DB_DBNAME=tes1
DB_DSN="mysql:host=${DB_HOST};dbname=${DB_DBNAME}"

// skenario 2
DB_NAME=tes1
DB_DSN="mysql:host=${DB_HOST};dbname=${DB_NAME}"
```

for `A3. Session-name contradiction between FR-1.2 and FR-4.1` no need it.
this `$_ENV['APP_CODE'] . '_admin_session'` enought dan menjadi tanggung jawab user.

for `B1. APP_URL / @web role (§3.4 vs FR-2.3)` you wrong, itu sudah benar, see:
- <https://www.yiiframework.com/doc/api/2.0/yii-web-urlmanager#$baseUrl-detail>
- <https://www.yiiframework.com/doc/api/2.0/yii-web-request#$baseUrl-detail>

for `B2. "Session name" vs "session component name"` dont overthing about this.

for `B3. APP_CODE validation is unspecified` secara umum,
ini digunakan sebagai penamaan sessio dan cookie,
supaya tidak konflik jika multiple app.

for `B4. APP_ENV value set is unspecified` gak usah dipikirkan,
itu sudah jadi urusan developer, yg pasti pilihannya hanya ada `dev|test|prod`.

for `C1. config/web.php and config/console.php minimum contents are not specified` gak usah sejauh itu, cantumkan saja
for `C2. config/modules/admin.php contents are not specified` gak usah sejauh itu, cantumkan saja

for `C3. config/local.php — how is it created and when is it merged?` just follow how yii2 use it.
untuk penamaan jangan `config/local.stub.php` tapi `config/stub.local.php`.
jadi prefix `stub.` harus selalu ada didepan, ini berlaku kesemuanya.

for `C4. .gitignore is not specified` simplify it, tidak perlu generate, harus selalu ada.
yaitu dengan cara, folder yg diignore didalamnya harus ada file `.gitignore` dengan isi:
```
*
.gitignore
```

for `C5. tests/ structure misses _bootstrap.php and config/test.php` gak usah sejauh itu, cantumkan saja
for `C6. init does not personalize defaults from the project directory name` gak usah sejauh itu, cantumkan saja.

for `C7. yii2-debug is not decided` dont include it by default, itu urusan developer.
tapi khusus `yii2-gii` harus by default.

for `C8. Console command behaviors are under-specified` gak usah sejauh itu, cantumkan saja.
for `C10. composer.lock decision` harus selalu komit by default, regardless.
for `C11. Extraction path — where is docs/extract-module.md?` why you asking me? you are the one who making the SRS.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
for `3.5 Bootstrap and Entry Scripts` this section is wrong in many way.
- you modifying `poulic/index.php` and replacing how it work
- you modifying `config/bootstrap.php` and replacing how it work

i am good with it, but you have to give me your reasons first.
dont update the SRS yet, answers that.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
████████████████████████████████████████████████████████████████████████████████████████████████
████████████████████████████████████████████████████████████████████████████████████████████████
bantu realisasikan @apps/yii2-new-srs.md di `apps/yii2-new`.

sebagai panduan dan referensi, aku sudah setup official yii2 app template:
- `apps/yii2-app-basic`
- `apps/yii2-app-advanced`

When in doubt, prompt it out.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
████████████████████████████████████████████████████████████████████████████████████████████████
████████████████████████████████████████████████████████████████████████████████████████████████
