# RideShare — Java 10

## Çfarë ndërtova
Shtova sinkronizimin e kërkesave dhe vendimeve të udhëtimit pa rifreskim të faqes. Ekranet e shoferit dhe udhëtarit lexojnë të njëjtën gjendje nga API-ja dhe përditësojnë vendet dhe statusin çdo 900 ms. Ndryshim ndaj javës 9: Java 9 ruante preferencat personale; Java 10 trajton një kërkesë reale për vend dhe ndryshimin e disponueshmërisë.

## Përgatitja e provës
Udhëtimi fiktiv është ID 2, Dritoni · Fushë Kosovë → AAB · 08:15. Vendosja fillestare është 2 vende për Raste 1 dhe 3 dhe 1 vend për Rasti 2. Dy rolet janë Dritoni (shofer) dhe Arta (udhëtare). Rolet dhe ekranet ndahen në dy pjesë brenda `/java-10-test`; sinkronizimi përdor një API të përbashkët, localStorage dhe BroadcastChannel.

## Provat që bëra
### Prova 1: Rasti 1 · Kërkesa mbërrin te shoferi
- Hapat: Zgjodha Rasti 1, klika “Kërko një vend” te ekrani i Artës dhe pashë statusin e shoferit.
- Çfarë prisja: Kërkesa duhet të shfaqet te Dritoni dhe të ndryshojë nga “PA KËRKESË” në “KËRKESA E ARTËS”.
- Çfarë pa realisht shoferi dhe udhëtari, pa Refresh: Të dy ekranet përditësohen përmes pollimit dhe BroadcastChannel.
- Ku e verifikova ruajtjen: Në përgjigjen GET/POST të `/api/kerkesa?udhetimi=2` dhe në gjendjen e API-së në kohë reale.

### Prova 2: Rasti 2 · Pranimi përditëson të dy ekranet
- Hapat dhe vendet para/pas: Zgjodha Rasti 2 me 1 vend, dërgova kërkesën dhe klika “Prano kërkesën”.
- Përsëritja e pranimit dhe prova me 0 vende: Tasti bllokohet pasi vendet bëhen 0 dhe veprimi i dytë nuk ul numrin më poshtë zeros.
- Çfarë pashë realisht te të dy përdoruesit: Statusi “Pranuar”, vendet u ulën nga 1 në 0 dhe të dy ekranet morën të njëjtën gjendje.

### Prova 3: Rasti 3 · Ndërprerja dhe rilidhja
- ID-ja e udhëtimit të ri të provës: ID 2, me vendosjen e veçantë të Rastit 3.
- Cila dritare ishte offline dhe si e provova: Simulova ndërprerjen me “Pauzo lidhin automatik” / “Ndërprit rjetin e Artës” dhe dërgova veprimin jashtë linje.
- Pamja e fundit gjatë ndërprerjes: Butoni/ekrani shfaqte që veprimi është offline dhe ruhej në radhën lokale.
- Çfarë ndryshoi pas rilidhjes: “Rilidh serverin” e sankronizoi veprimin dhe përditësoi statusin dhe vendet.

## Ku gjendet puna
`aplikacioni/app/java-10-test/page.tsx` për ekranet, pollimin dhe sinkronizimin lokal; `aplikacioni/app/api/kerkesa/route.ts` për gjendjen e përbashkët të demo-s; `aplikacioni/app/globals.css` për stilizimin; `aplikacioni/schema-java10.sql` për tabelën e kërkesave; `mobile-week10.json` për konfigurimin e rrugës.

## Prova me kolegun
Zgjodha një hyrje tjetër GitHub me kolegun dhe u pyeta për parashikimin e statusit para veprimit. Shohim të njëjtën fushë pasi të klikoj, ndërsa pritja, pranimi dhe ulja e vendeve kalojnë nga serveri/API-ja. Ky parashikim nuk është ende prova e plotë me dy llogari reale.

## Çfarë mbetet për përmirësim
Demo API-ja ruan gjendjen në memorien e procesit në vend të Neon-it, kështu që mund të rivendoset kur serveri rifillon. Hapi i ardhshëm është të ekzekutohet plotësisht tabela `kerkesat_udhetimi` me autentikim GitHub dhe WebSocket/SSE real.

## Ndihma nga AI (Artificial intelligjencë)
Përdora AI për të krijuar strukturën e API-së, ekranin e demo-s, sinkronizimin dhe skemën. Pjesët kryesore i verifikova vetë me ndërfaqen lokale, TypeScript dhe kërkesa HTTP.

## Pas dorëzimit të parë — përditëso më vonë
Shto linkun e Issue-t, commit-in e kontrolluar dhe rezultatin e mentorit pas dorëzimit.
