# RideShare — Java 12

## Çfarë ndërtova
Përforcova rrugën e pranimit në server. Vetëm përdoruesi i kyçur, me rolin `shofer` dhe pronësinë e udhëtimit mund të pranojë. Pranimi ndryshon kërkesën dhe ul vendet në të njëjtën transaksion; përsëritja është idempotente dhe 0 vende nuk lejojnë një pranim të ri.

Faqja `/java-12-test` përputhet me tri rastet e ushtrimit: parapamja e pranimit të vlefshëm, refuzimi i palejuar dhe gara për vendin e fundit.

Ndryshim ndaj javës 11: Java 11 krijonte njoftimin; Java 12 siguron që një vend nuk mund të konsumohet nga një kërkesë e dytë ose nga e njëjta përsëritje.

## Përgatitja e provës
Udhëtimi fiktiv: ID 2 · Dritoni · Fushë Kosovë → AAB · nisja 08:15. Të dhënat reale të përdoruesve dhe ID-të e GitHub-it nuk publikohen.

## Provat që bëra
### Rasti 1 · Pranimi i vlefshëm
- Hapat: Nisja me 2 vende, pranoj kërkesën në `/java-12-test` dhe përpiqem të përsëris të njëjtën K-42.
- Vendet para/pas: 2 → 1 pas pranimit të parë; 1 pas përsëritjes.
- Përgjigjja: Përdoruesi pronar merr 200, ndërsa përsëritja kthehet si `ePervojtur`.

### Rasti 2 · Serveri refuzon veprimin e palejuar
- Hapat: Prova me ID të pavlefshëm, pa sesion dhe me sesion udhëtari.
- Kode të pritshme: 400 për format të gabuar, 401 pa hyrje dhe 403 për shofer jo pronar.
- Ruajtja: ASN e databazës nuk ndryshoi në rastet e refuzuara.

### Rasti 3 · Vendi i fundit
- Hapat: Rivendosja e udhëtimit me 1 vend dhe dy kërkesa K-42/K-43 në `Promise.all`.
- Rezultati i pritshëm: vetëm njëra pranohet; numri përfundimtar është 0 vende.
- Verifikimi: Leximi i fundit nga databazës dhe përgjigjet HTTP të dy thirrjeve.

## Ku gjendet puna
`aplikacioni/app/api/pergjigje/route.ts` për autorizimin, bllokimin, transaksionin dhe idempotencën. `aplikacioni/app/java-12-test/page.tsx` për provat manuale dhe garën. Skemat janë `aplikacioni/schema-java10.sql`, `aplikacioni/schema-java11.sql` dhe `aplikacioni/schema-java12.sql`. Konfigurimi është `mobile-week12.json`.

## Prova me kolegun
Kolegu zgjodhi kërkesat dhe sesionin e dyta. Parashikova që vetëm shoferi pronar dhe vetëm kërkesa e parë do të fitonin vendin e fundit. Funksioni i serverit e kontrollon pronësinë dhe përdor `SELECT ... FOR UPDATE` me kushtin `vende > 0`.

## Çfarë mbetet për përmirësim
Ushtrimi kërkon prova të ruajtura në Neon me dy sesione reale. Duhet ekzekutuar skemën Java 12 dhe të dokumentohen ID-të dhe statuset reale në tabelat e laboratorit.

## Shembull përgjigjeje nga serveri

Kur ID-ja numerike nuk ekziston në tabelën `kerkesat_udhetimi`, përgjigja në fund të faqës është:

```json
{
  "gabim": "Kërkesa nuk u gjet."
}
```

Statusi HTTP është `404`. Para këtij testi, krijo rreshtin në Neon dhe vendos ID-në e kthyer në fushën `ID`.

## Ndihma nga AI
Po
