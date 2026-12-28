# RideShare — Java 14

## Përgatitja e mjedisit
- Repository: RideShare Mobile
- Commit: ende pa commit të Java 14 në këtë kontroll; dokumento SHA-në pas commit/push.
- Komanda lokale: `cd aplikacioni`
- Instalimi: `npm ci`
- Nisja: `npm run dev`
- Testet: `npm test`
- Build: `npm run build`

## Prova 1 · Pranimi i vlefshëm
Përgatita një udhëtim U7 me 1 vend dhe kërkesën K2 të Artës në pritje. Me llogarinë e shoferit pronar, pranimi duhet të ndryshojë statusin në `pranuar` dhe vendet në 0. Përsëritja e së njëjtës kërkese nuk duhet të ulë vendet sërish.

## Prova 2 · Vendi i fundit është zënë
Përgatita dy kërkesa në pritje për një vend. Pas pranimit të kërkesës së parë, kërkesa e dytë duhet të marrë `409 Conflict` dhe të mbetet `ne_pritje`.

## Prova 3 · Shoferi tjetër nuk ka leje
Përgatita udhëtimin U7 me pronar Dritonin dhe U9 me pronar Benin. Në sesionin e Benit provoj pranimin e K2 nga U7. Serveri duhet të kthejë `403 Forbidden`, kërkesa të mbetet në pritje dhe vendet të mos ndryshojnë.

## Testet dhe build-i
Testet janë në `aplikacioni/tests/pranim.test.mjs`. Njësia e pastër përdoret nga `aplikacioni/lib/pranim.ts`, ndërsa rruga reale përdor të njëjtin kontroll për pronarin, rolin, statusin dhe vendet.

Rezultati i pritshëm i tri testeve është:
- Pranimi i vlefshëm: `ok = true`, `status = 200`
- 0 vende: `ok = false`, `status = 409`
- Shofer jo pronar: `ok = false`, `status = 403`

Gjendja reale në Neon/telefon dokumentohet vetëm me të dhëna fiktive.

## Build dhe CI
`npm test` dhe `npm run build` ekzekutohen nga `aplikacioni/`. Commit-i i dorëzimit ruhet në Git dhe do të krahasohet me GitHub Actions. Deployment-i në Vercel duhet të përdorë të njëjtin commit.

Kontrolli lokal i Java 14:
- `npm test`: 3/3 teste kaluan.
- `tsc --noEmit`: kaloi.
- `npm run build`: Next.js kompilohej dhe gjeneronte route-t, pastaj u ndal në kontrollin e versionit të Next.js për një advisori sigurie të njohur.
- Versioni nuk u ndryshua, në përputhje me kërkesën për të mos instaluar versione të tjera.

## Demoja publike
URL-ja Vercel: `[PLOTËSO PAS DEPLOYMENTIT]`

Hapat e provës në dy sesione:
1. Arta kërkon vend.
2. Dritoni pranon K2.
3. Të dy sesionet rifreskojnë faqen dhe shohin statusin e pranuar.
4. Numri i vendeve është i njëjtë në të dy sesionet.

Pajisja, ora dhe rrjedha reale dokumentohen pas publikimit.

## Kufizimet
Demoja publike varet nga variablat GitHub/Neon në Vercel. Build-i dhe testet nuk provojnë vetë dy sesione realiste pa një llogari testimi dhe të dhëna fiktive.
