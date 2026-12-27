# RideShare — Java 11

## Çfarë ndërtova
Shtova njoftime personale për udëtarët pas pranimit ose refuzimit të kërkesës. Njoftimi lidhet me kërkesën dhe udhëtimin, ruhet në server dhe shënohet si i lexuar vetëm pas hapjes nga marrësi.

Ndryshim ndaj javës 10: Java 10 sinkronizonte statusin e kërkesës dhe vendeve; Java 11 shton historinë e njoftimeve, numrin e palexuar dhe `read_at`.

## Përgatitja e provës
Udhëtimi fiktiv është ID 2, Dritoni është shoferi pronar, Arta është udhëtare dhe vende fillestare janë 2. Kërkesa provë është ID 42. Rolet ruhen në sesionin GitHub dhe listat lexohen sipas ID-së së marrësit.

## Provat që bëra
### Rasti 1 · Përgjigjia bëhet njoftim
- Hapat: Krijova kërkesën 42, dërgova përgjigjen nga shoferi dhe kontrollova API-në e njoftimeve.
- Çfarë prisja: Një rekord në `njoftimet`, status `pranuar`, një njoftim për Artën dhe numër 1.
- Çfarë pa realisht: Shfaqja dy-role dhe toast-i një herë, pa Refresh manual.
- Ku e verifikova ruajtjen: `schema-java11.sql`, API `/api/pergjigje` dhe `/api/njoftimet`.

### Rasti 2 · Hapja dhe shënimi si i lexuar
- Hapat: Hapa njoftimin dhe POSTova `njoftimiId`.
- Çfarë prisja: Detajet e K-42 dhe numri 0 pas konfirmimit të serverit.
- Çfarë pashë realisht: Historia mbeti në listë dhe leximi nuk ndryshoi kërkesën.

### Rasti 3 · Rilidhja pa njoftime të dyfishta
- Hapat: Vendosa ekranin e Artës offline, pranoi shoferi dhe rilidhja rrjetin.
- Çfarë prisja: Pas pollimit të ardhshëm, një njoftim dhe pa toast të dytë për të njëjtën ID.
- Kufizimi i testuar: Demo-ja pa Neon është për lexim vizual; verifikimi i saktë varet nga ekzekutimi i skemave dhe dy sesione realiste.

## Ku gjendet puna
`aplikacioni/app/java-11-test/page.tsx` paraqet dy role, polling-un dhe toast-in. `/api/njoftimet` lexon dhe shënon si të lexuar. `/api/pergjigje` ruan përgjigjen, njoftimin dhe vendet në transaksion. Skemat janë `schema-java10.sql` dhe `schema-java11.sql`; konfigurimi është `mobile-week11.json`.

## Prova me kolegun
Për dy sesione GitHub, testojmë në një dritare normale dhe një private. Shoferi duhet të shohë kërkesën dhe udhëtari duhet të marrë vetëm njoftimin e ID-së së tij. Hub-i pollon çdo 4 sekonda; leximi i përsëritur nuk krijon toast të ri.

## Çfarë mbetet për përmirësim
Web Push nuk u konfigurua. Gjithashtu kërkon ekzekutim të `schema-java10.sql` dhe `schema-java11.sql` në Neon. Tabela reale e kërkesave dhe sesionet reale duhet të verifikohen me dy llogari para dorëzimit.

## Ndihma nga AI
Përdora AI për të krijuar API-të, skemën, faqen e provës dhe raportin. Pjesët kryesore i verifikova me TypeScript, build dhe endpoint-e HTTP.
