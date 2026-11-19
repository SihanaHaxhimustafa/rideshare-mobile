# RideShare — Java 4 · Neon dhe PostgreSQL

Ruaje këtë skedar si java-04.md pranë README, jashtë aplikacioni/.
Plotëso të gjitha përgjigjet; hiqi shenjat .
Mos vendos DATABASE_URL, pamje të kredencialeve ose të dhëna reale.

## Çfarë ndërtova
Këtë javë, aplikacionin RideShare e lidha me bazën e të dhënave Neon duke përdorur PostgreSQL. Lista e udhëtimeve dhe faqja e detajeve i lexojnë të dhënat nga e njëjta databazë përmes serverit Next.js. Kjo do të thotë se kur ndryshon ora e një udhëtimi në bazën e të dhënave, edhe listimi dhe faqja e detajeve e shfaqin vlerën e re pas rifreskimit, sepse të dy përdorin të njëjtin burim të dhënash dhe të njëjtin query në server.

## Provat që bëra
### Prova 1: Ndryshimi në databazë shfaqet në aplikacion
Ndryshova orën e udhëtimit me ID 2 nga 08:15 në 08:25 në SQL Editor. Pas rifreskimit, lista tregoi 08:25 dhe faqja e detajeve tregoi gjithashtu 08:25. Mbasi ktheva orën përsëri në 08:15 dhe kontrollova sërish, të dy ekranet u rifreskuan me 08:15.

### Prova 2: Lista bosh dhe rikthimi
Shtova përkohësisht `WHERE false` te pyetja që lexon udhëtimet. Aplikacioni tregoi mesazhin për listën bosh: "Nuk ka udhëtime të disponueshme." Pasi e hoqa `WHERE false`, tri kartat u shfaqën përsëri normalisht.

### Prova 3: Lidhja mungon, rikthimi dhe siguria
Ndryshova përkohësisht emrin e variablës `DATABASE_URL` në skedarin `.env.local` dhe e rinisa serverin. Aplikacioni nuk mundi të lidhej me bazën e të dhënave dhe shfaqi mesazhin e gabimit të lidhjes. Pasi e riktheva emrin e saktë dhe e rinisa serverin, aplikacioni punoi përsëri. Kontrollova edhe që `.env.local` të mos përfshihej në listën e skedarëve të dërguar në GitHub; kjo ishte e sigurt dhe nuk shfaqej në listë.

## Ku gjendet puna
Në këtë javë, puna kryesore është në konfigurimin e lidhjes me Neon dhe në përdorimin e PostgreSQL për të lexuar të dhënat e udhëtimeve. Skema bazë e të dhënave është e ndërtuar për tabelën e udhëtimeve; në këtë repo nuk ekziston një skedë `schema.sql` e caktuar në hapin e kësaj jave, por logjika e aplikacionit dhe konfigurimi i lidhjes janë të vendosura në projekt. Skedarët kryesorë të ndryshuar janë: `aplikacioni/lib/udhetimet.ts`, `aplikacioni/app/page.tsx`, `aplikacioni/app/udhetimi/[id]/page.tsx`, dhe skedari i dokumentimit `java-04.md`.
Repository: projekti është në folderin lokal `rideshare-mobile` dhe nuk ka URL publik të GitHub-it të konfiguruar në këtë moment. Nëse përdoret Vercel, mund të shtohet linku i aplikacionit më vonë.

## Çfarë mbetet për përmirësim
Një kufizim i rëndësishëm është se kërkesa për rezervimin e udhëtimit është ende vetëm simulim dhe nuk kryen rezervim real. Hapi im i ardhshëm është të shtoj një sistem të vërtetë rezervimi dhe kontrollin që shoferët të mund t'i ndryshojnë vetëm udhëtimet e tyre. Kërkesa “Në pritje” mbetet simulim; nuk ka rezervim real.

## Ndihma nga AI (Artificial Intelligence – inteligjencë artificiale)
Përdora AI për të kuptuar kërkesat e detyrës dhe për të organizuar strukturën e dokumentit. Verifikova manualisht të dhënat, mesazhet dhe hap pas hapi të testimit në aplikacion, për t'u siguruar se përmbajtja e dokumentit përputhet me rezultatin real të punës. 
