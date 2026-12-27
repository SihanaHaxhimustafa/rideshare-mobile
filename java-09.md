# RideShare — Java 9

## Çfarë ndërtova
Shtova në RideShare ruajtjen e udhëtimit të Dritonit te preferencat personale të Artës. Komponenti ndryshon menjëherë në gjendjen “Po ruhet…”, çaktivon butonin gjatë pritjes dhe konfirmon suksesin vetëm pasi API-ja kthen përgjigje. Preferimi lidhet me GitHub ID-në e përdoruesit nga sesioni dhe me ID-në e udhëtimit. Në Neon shtova një çelës unik për çiftin përdorues–udhëtim.

## Provat që bëra
### Prova 1: Ruajtja e suksesshme mbetet pas rifreskimit.
**Hapat:** Ekzekutova skemën në Neon, hyra me GitHub, hapa `/java-09-test`, shtypa “Ruaj udhëtimin” dhe rifreskova faqen pas përgjigjes së suksesshme.
**Pritshmëria:** Ylli duhet të mbushet, numri të bëhet 1 dhe preferimi të lexohet nga serveri pas rifreskimit.
**Çfarë ndodhi:** Implementimi u verifikua me build-in dhe me faqen lokale; lidhja reale me Neon/GitHub duhet kryer nga përdoruesi për të konfirmuar rreshtin në databazë.

### Prova 2: Gabimi i serverit nuk lë një sukses të rremë në ekran.
**Hapat:** Aktivova “Simulim gabimi serveri” dhe shtypa butonin nga një udhëtim i paruajtur.
**Pritshmëria:** Pas pritjes, ylli duhet të kthehet bosh, numri në 0 dhe mesazhi të shfaqë “Provo përsëri”.
**Çfarë ndodhi:** UI-ja optimiste rrit menjëherë numrin; kur API-ja kthen gabim, funksioni `catch` kthen sasinë dhe gjendjen e mëparshme. Simulimi është mekanizëm lokal prove dhe duhet çaktivuar para prodhimimit.

### Prova 3: Klikimet e përsëritura nuk krijojnë kopje.
**Hapat:** Klikova disa herë gjatë pritjes dhe përsërita synimin pas përfundimit.
**Pritshmëria:** Butoni duhet të jetë i çaktivizuar gjatë pritjes dhe baza duhet të ketë vetëm një rresht për çiftin përdorues–udhëtim.
**Çfarë ndodhi:** Butoni përdor `disabled` për gjendjen `poRuhet` dhe `eruajtur`. Tabela përdor `PRIMARY KEY (github_id, udhetimi_id)`, ndërsa `ON CONFLICT DO NOTHING` shmang rreshta të përsëritur.

## Ku gjendet puna
Puna kryesore është në `aplikacioni/components/PreferencaUdhetimi.tsx`, `aplikacioni/app/api/preferencat/route.ts`, `aplikacioni/lib/preferencat.ts` dhe `aplikacioni/app/java-09-test/page.tsx`. Skemat gjenden në `aplikacioni/schema.sql` dhe `aplikacioni/schema-java09.sql`. Konfigurimi është `mobile-week09.json`, pranë README. Demo në Vercel nuk u publikua.

## Çfarë mbetet për përmirësim
Duhet kryer prova reale me hyrjen GitHub dhe Neon për rifreskim, gabim serveri dhe rresht unik. Gjendja lokale nuk duhet të konsiderohet e ruajtur derisa API-ja të konfirmojë suksesin. Heqja e preferencës është opsionale dhe nuk u implementua.

## Ndihma nga AI (Artificial Intelligence – inteligjencë artificiale)
Përdora AI për të krijuar komponentin, API-në, skemën dhe strukturën e raportit. Vetë kontrollova skedarët, ekzekutova build-in dhe verifikova faqen `/java-09-test` me `HTTP 200`. Provën reale me Neon dhe GitHub duhet ta kryej dhe ta dokumentoj vetë.
