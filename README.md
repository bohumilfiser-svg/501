# Šipky 301/501 – Android aplikace

Webová aplikace zabalená do Androidu pomocí Capacitoru. Funguje bez internetu.

## Cesta 1: APK se sestaví samo na GitHubu (nemusíš nic instalovat)
1. Na github.com si založ účet (zdarma) a vytvoř nový repozitář, např. "sipky".
2. Do repozitáře nahraj všechny soubory z této složky včetně skryté složky .github
   (Add file > Upload files, přetáhni obsah složky).
3. Otevři záložku Actions. Sestavení se spustí samo (trvá asi 5 minut).
   Případně vyber "Build APK" a dej "Run workflow".
4. Po dokončení otevři běh, dole v sekci Artifacts stáhni "sipky-apk" (zip s app-debug.apk).
5. Soubor app-debug.apk pošli do telefonů (Messenger, e-mail, kabel, Disk...).

## Cesta 2: sestavení v Android Studiu
1. Nainstaluj Node.js 20 a Android Studio.
2. V této složce spusť:
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
3. V Android Studiu: Build > Build Bundle(s) / APK(s) > Build APK(s).
   Soubor najdeš v android/app/build/outputs/apk/debug/app-debug.apk

## Instalace v telefonu
1. Otevři soubor app-debug.apk.
2. Android se zeptá na povolení instalace z neznámých zdrojů pro aplikaci, ze které
   soubor otevíráš (Chrome, Soubory, Messenger...). Povol to.
3. Dej Instalovat. Hotovo, ikona se objeví v seznamu aplikací.

Pokud Google Play Protect hlásí varování, dej "Přesto instalovat" nebo "Více podrobností".
Je to normální u aplikací, které nejsou z obchodu.

## Úprava aplikace
Celá aplikace je v souboru www/index.html. Po změně sestav APK znovu.
