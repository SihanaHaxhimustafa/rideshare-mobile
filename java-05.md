# RideShare — Java 5 · Hyrja dhe lejet

## Çfarë ndërtova
Identiteti vërtetohet përmes hyrjes me GitHub dhe ID-ja e llogarisë ruhet në sesion. Roli (`udhetar` ose `shofer`) ruhet veçmas në tabelën `profilet` në Neon. Pronësia ruhet te `udhetimet.shofer_id`. Serveri lejon ndryshimin e orës vetëm kur përdoruesi është shofer dhe ID-ja e tij përputhet me pronarin e udhëtimit.

## Provat që bëra
### Prova 1: Hyrja, rifreskimi dhe dalja
Hyrja me GitHub funksionoi. Në fillim paneli shfaqi gabim lidhjeje me Neon; pas ekzekutimit të SQL-së së Javës 5, paneli u hap. E rifreskova panelin dhe sesioni vazhdoi. Pas daljes, paneli kërkoi përsëri hyrje.

### Prova 2: Shoferi ndryshon udhëtimin e vet
Si shofer, ndryshova orën e udhëtimit ID 2 në 08:25. E kontrollova ndryshimin në panel, listë, detaje dhe Neon; më pas e riktheva orën në 08:15.

### Prova 3: Veprimi pa leje refuzohet
Nuk e kam kryer ende provën: nuk e ndryshova ID-në e formularit në 1, nuk provova ruajtjen dhe nuk e kontrollova orën e ID 1 në Neon.

## Ku gjendet puna
Repository-n nuk e kam publikuar ende në GitHub dhe demo në Vercel nuk kam publikuar. Skedarët e Java 5 janë në dosjen `aplikacioni/`: `schema-java05.sql`, `lib/auth.ts`, `lib/lejet.ts`, `app/api/auth/[...nextauth]/route.ts`, `app/panel/page.tsx`, `app/panel/actions.ts` dhe `components/Hyrja.tsx`. `lib/db.ts` ekzistues u ripërdor dhe lidhja për panelin u shtua te `app/page.tsx`.

## Çfarë mbetet për përmirësim
Kërkesa për vend mbetet simulim. Më pas do të shtoja ruajtjen e kërkesave në databazë dhe kontrollin e vendeve të lira.

## Ndihma nga AI (Artificial Intelligence – inteligjencë artificiale)
Përdora AI për të zbatuar udhëzimet e Javës 5 dhe për ndihmë me konfigurimin e hyrjes GitHub dhe lidhjen me Neon. Vetë krijova OAuth App, vendosa kredencialet në `.env.local`, ekzekutova SQL-në në Neon dhe provova hyrjen, rifreskimin, daljen dhe ndryshimin e orës. Prova e refuzimit për ID 1 nuk është kryer ende.
