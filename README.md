# Unraid Lizenz kaufen: Welche Lizenz brauchst du wirklich, was kostet sie nach dem ersten Jahr – und wann sich Lifetime rechnet (Preise, Gerätelimit, Upgrade-Pfade)

Unraid kostet einmalig **49 US-Dollar (Starter), 109 US-Dollar (Unleashed) oder 249 US-Dollar (Lifetime)**. Alle drei sind unbefristete Lizenzen ohne Abo. Wer mehr als sechs Speichergeräte anschließen will, muss Unleashed oder Lifetime nehmen; für die meisten Selbstbau-Server mit vier bis acht Platten passt **Unleashed für 109 US-Dollar**. Starter reicht nur, wenn du dauerhaft bei sechs Geräten bleibst, Paritätsplatte und Cache-SSD mitgezählt.

Im ersten Jahr sind bei allen drei Lizenzen Updates enthalten. Danach kostet der Update-Zugang bei Starter und Unleashed optional **36 US-Dollar pro Jahr**; Lifetime enthält Updates für die Lebensdauer des Produkts und kostet dafür sofort 249 US-Dollar. Wer den Server länger als etwa vier Jahre mit Updates betreiben will, fährt mit Lifetime günstiger.

> **Kurz entscheiden:** 4–8 Platten, Docker-Container, eventuell eine VM → **Unleashed, 109 US-Dollar einmalig**, ein Jahr Updates inklusive, danach 36 US-Dollar pro Jahr, wenn du neue Versionen willst. Sicher bei höchstens sechs Geräten → Starter, 49 US-Dollar. Server läuft dauerhaft am Netz und soll fünf Jahre und länger Sicherheits-Patches bekommen → Lifetime, 249 US-Dollar.
> 👉 [Unleashed-Lizenz für 109 US-Dollar im Unraid-Konto kaufen](https://account.unraid.net/buy?via=a68991)

| Lizenz | Speichergeräte | Updates inklusive | Preis (einmalig) | Kaufen |
| --- | --- | --- | --- | --- |
| **Starter** | bis 6, Paritätsplatte zählt mit | 1 Jahr, danach 36 $/Jahr optional | **49 US-Dollar** | [Starter wählen](https://account.unraid.net/buy?via=a68991) |
| **Unleashed** | unbegrenzt (Array bis 30 Laufwerke, bis 34 Pools mit je bis zu 200 Geräten) | 1 Jahr, danach 36 $/Jahr optional | **109 US-Dollar** | [Unleashed wählen](https://account.unraid.net/buy?via=a68991) |
| **Lifetime** | unbegrenzt (gleiche Grenzen wie Unleashed) | für die Lebensdauer des Produkts | **249 US-Dollar** | [Lifetime wählen](https://account.unraid.net/buy?via=a68991) |

Preise in US-Dollar, geprüft im Dezember 2026 auf der offiziellen Preisseite. Jede Lizenz gilt pro Server, läuft nicht ab und ist nicht rückerstattbar. Eine kostenlose Lizenzstufe gibt es nicht, dafür eine **30-Tage-Testversion ohne Gerätelimit**, die sich zweimal um je 15 Tage verlängern lässt.

## Die drei Lizenzen unterscheiden sich nur an zwei Stellen

Der Funktionsumfang ist bei Starter, Unleashed und Lifetime identisch: Paritäts-Array mit gemischten Plattengrößen, ZFS-, BTRFS- und XFS-Pools, Docker-Container, KVM-Virtualisierung, über 10.000 Community Apps, VPN- und Tailscale-Zugriff, 24 Sprachen. Unterschiedlich sind allein die Zahl der anschließbaren Speichergeräte und der Zeitraum, in dem Updates inklusive sind.

Beim Starter-Limit zählt jedes Speichermedium, das vor dem Start des Arrays angeschlossen ist, mit Ausnahme eines eMMC-Geräts und eines USB-Geräts. Der Boot-Stick fällt also nicht ins Kontingent, eine NVMe als Cache schon.

Ein Beispiel: eine Paritätsplatte, vier Datenplatten und eine Cache-SSD sind sechs Geräte. Damit ist der Starter voll, die nächste Platte braucht Unleashed. Wer knapp plant und später zwei Platten nachschiebt, landet beim Upgrade bei insgesamt 118 US-Dollar statt 109 beim Direktkauf.

Unleashed und Lifetime heben das Gerätelimit auf. „Unbegrenzt“ heißt in der Unraid-Dokumentation, dass die Grenzen von Hardware und Betriebssystem kommen und nicht von der Lizenz. Das Array fasst maximal 30 Laufwerke (28 Daten plus 2 Parität), dazu kommen bis zu 34 benannte Pools mit bis zu 200 Geräten je Pool. **Lifetime bringt keine größeren Arrays als Unleashed.** Der Unterschied liegt ausschließlich beim Update-Zeitraum, wer mehr Kapazität braucht, kommt mit beiden gleich weit.

👉 [Starter für 49 US-Dollar prüfen, wenn sechs Geräte dauerhaft reichen](https://account.unraid.net/buy?via=a68991)

## Nach dem ersten Jahr entscheidet die Verlängerung über Sicherheitsupdates

Starter und Unleashed enthalten zwölf Monate Updates. Danach kannst du jährlich **36 US-Dollar** zahlen, musst aber nicht. Zahlst du nicht, bleibt die Lizenz gültig und die installierte Version läuft unbegrenzt weiter. Neue Hauptversionen bekommst du nicht mehr.

Patch-Releases innerhalb deiner Minor-Version bleiben verfügbar, solange diese unterstützt wird. Bist du bei 7.1 eingestiegen und die Lizenz läuft aus, kannst du trotzdem jede 7.1.x-Version installieren, solange 7.1 im Support ist. Lime Technology unterstützt immer die zwei zuletzt veröffentlichten Minor-Versionen; sobald eine neuere Version öffentlich wird, auch als Beta oder Release Candidate, fällt die älteste heraus und erreicht ihr End of Life.

Ab diesem Punkt gibt es für deine Version **keine Sicherheits-Patches und keine Fehlerbehebungen mehr**. Verlängern kannst du jederzeit, auch nach zwei Jahren ohne Updates; danach ist der Sprung auf eine unterstützte Version wieder frei.

Ein Server mit Docker-Containern, Fernzugriff und vielleicht noch einer Cloud-Anbindung gehört aktualisiert, dort sind die 36 US-Dollar pro Jahr gut angelegt. Ein reiner Backup-Kasten im Heimnetz, der einmal im Monat Daten annimmt, kommt auch eine Weile ohne neue Version aus.

Lifetime nimmt dir diese Entscheidung ab: Updates für die Lebensdauer des Produkts, keine jährliche Gebühr. Auf fünf Jahre gerechnet zahlst du 249 US-Dollar statt 109 plus vier Mal 36, also 253 US-Dollar.

👉 [Lifetime-Lizenz mit Updates ohne Jahresgebühr für 249 US-Dollar ansehen](https://account.unraid.net/buy?via=a68991)

## Was nach einem, drei und fünf Jahren auf dem Konto landet

Die Rechnung unterstellt, dass du jedes Jahr verlängerst und der Preis bei 36 US-Dollar bleibt. Ändert Unraid die Gebühr, verschieben sich die Summen.

| Nach … | Starter | Unleashed | Lifetime |
| --- | --- | --- | --- |
| 1 Jahr | 49 $ | 109 $ | 249 $ |
| 3 Jahren (2 Verlängerungen) | 121 $ | 181 $ | 249 $ |
| 5 Jahren (4 Verlängerungen) | 193 $ | 253 $ | 249 $ |
| 8 Jahren (7 Verlängerungen) | 301 $ | 361 $ | 249 $ |

Lifetime gegenüber Unleashed braucht 140 US-Dollar Differenz, das sind 3,9 Verlängerungsjahre. Ab der vierten Verlängerung ist Lifetime billiger. Gegenüber Starter sind es 200 US-Dollar Differenz, also 5,6 Jahre.

Wer nie verlängert, bleibt bei 49 beziehungsweise 109 US-Dollar und einer eingefrorenen Version. Das ist legitim, kostet aber irgendwann die Sicherheitsupdates.

## Später upgraden kostet 9 US-Dollar mehr, nicht mehr

Unraid rechnet Upgrades als einmalige Differenzgebühr ab, die auf den Kaufpreis obendrauf kommt.

| Upgrade | Gebühr (einmalig) | Summe bezahlt | Direktkauf |
| --- | --- | --- | --- |
| Starter → Unleashed | 69 $ | 118 $ | 109 $ |
| Starter → Lifetime | 209 $ | 258 $ | 249 $ |
| Unleashed → Lifetime | 149 $ | 258 $ | 249 $ |

In allen drei Fällen zahlst du neun US-Dollar mehr als beim direkten Kauf der Ziel-Lizenz. Das macht den Einstieg über Starter kalkulierbar: Wenn du unsicher bist, ob sechs Geräte reichen, fängst du mit 49 US-Dollar an; der spätere Wechsel zu Unleashed kostet dich im schlimmsten Fall 118 statt 109 US-Dollar.

Wer noch eine alte Basic-, Plus- oder Pro-Lizenz besitzt: Diese Tarife werden seit dem 27. März 2024 nicht mehr an Neukunden verkauft. Für Upgrades gelten weiter eigene Preise, Basic auf Unleashed 49 US-Dollar, Plus auf Unleashed 19 US-Dollar, Basic auf Plus 89 US-Dollar, Basic auf Pro 139 US-Dollar, Plus auf Pro 109 US-Dollar. Nach der damaligen Ankündigung behalten Bestandskunden ihre bisherigen Update-Rechte.

## Für wen sich der Kauf nicht lohnt

Unraid ist ein proprietäres NAS-Betriebssystem. Der Kern ist nicht offengelegt, und du kaufst eine Lizenz, keine Open-Source-Software. Wem Offenheit wichtiger ist als der Komfort, findet bei TrueNAS Community Edition (kostenlos, ZFS-basiert) oder OpenMediaVault (kostenlos, Debian-Basis) passendere Systeme.

Auch beim Tempo hat das Array Grenzen. Jede Datei liegt komplett auf einer Platte und liest sich mit deren Geschwindigkeit; Schreibvorgänge müssen zusätzlich die Parität aktualisieren. Ein Cache-Pool fängt das im Alltag ab, ein Striping-RAID ersetzt es nicht.

Und wer eigentlich nur zwei Platten plus externes Backup braucht, kauft sich mit einem NAS-Betriebssystem vor allem Arbeit ein.

## Kaufen, testen, umziehen: der praktische Teil

**Teste zuerst.** Die Testversion läuft 30 Tage mit vollem Funktionsumfang und ohne Gerätelimit; beim ersten Start braucht sie eine Internetverbindung zur Validierung. Zweimal lässt sie sich um je 15 Tage verlängern, insgesamt also 60 Tage. Die Verlängerung findest du nach dem Stoppen des Arrays unter *Tools → Registration*. Eine Testlizenz hängt am ursprünglichen Boot-Stick und lässt sich nicht auf einen neuen Datenträger mitnehmen.

**Kaufe dann an einer von zwei Stellen.** Entweder direkt in der WebGUI über das Menü oben rechts beziehungsweise unter *Tools → Registration*, oder als Aktivierungscode auf der Unraid-Website. Codes verfallen nicht und lassen sich später einlösen, praktisch, wenn du erst noch Hardware besorgen willst.

**Kalkuliere die Endgültigkeit ein.** Alle Verkäufe sind endgültig, Rückerstattungen gibt es nicht. Die Testphase ist deshalb kein Bonus, sondern deine einzige Absicherung. Bezahlt wird in US-Dollar über Stripe oder PayPal.

👉 [Alle drei Lizenzen und die aktuelle Preisseite vergleichen](https://unraid.net/pricing?via=a68991)

**Ein Server, eine Lizenz.** Wer zwei Maschinen parallel betreibt, braucht zwei Lizenzen. Für Reseller gibt es beim Checkout eine OEM-Option, ab zehn Lizenzen auf Anfrage Sonderkonditionen.

### Wenn der USB-Stick stirbt

Die Lizenz hängt an der GUID des Boot-Sticks, nicht am Server. Bei einem Defekt kaufst du nichts nach: neues Qualitäts-USB-Laufwerk bespielen, davon booten, unter *Tools → Registration* auf **Replace Key** klicken. Der erste Umzug ist jederzeit möglich, danach erlaubt das automatische System einen weiteren alle zwölf Monate. Wer früher wechseln muss, wendet sich mit beiden GUIDs an den Support.

Zwei Dinge gehen dabei schief: Billigsticks ohne eindeutige GUID lassen sich gar nicht registrieren, und ohne Backup des Boot-Sticks musst du die Konfiguration neu aufsetzen. Unraid Connect oder *Main → Boot Device → Boot Device Backup* erledigen das.

## FAQ

**Ist Unraid inzwischen ein Abo?**
Nein. Alle drei Lizenzen sind unbefristet und laufen nicht ab. Bei Starter und Unleashed kommt nach dem ersten Jahr eine freiwillige Update-Gebühr von 36 US-Dollar pro Jahr dazu; bezahlst du sie nicht, behältst du Lizenz und Version.

**Was zählt beim Starter-Limit als Gerät?**
Jedes Speichermedium, das vor dem Start des Arrays angeschlossen ist, außer einem eMMC- und einem USB-Gerät. Paritätsplatte, Datenplatten und Cache-SSDs zählen mit, der Boot-Stick nicht.

**Kann ich später auf eine größere Lizenz wechseln?**
Ja, jederzeit über *Tools → Registration* oder das Kundenkonto. Starter auf Unleashed kostet 69 US-Dollar, Starter auf Lifetime 209, Unleashed auf Lifetime 149. Mit dem Kaufpreis zusammen sind das jeweils neun US-Dollar mehr als beim Direktkauf.

**Verliere ich meine Lizenz, wenn ich nicht verlängere?**
Nein. Du behältst Lizenz und installierte Version unbegrenzt. Du bekommst nur keine neuen Hauptversionen und, sobald deine Minor-Version das End of Life erreicht, auch keine Sicherheits-Patches mehr.

**Gibt es eine Rückerstattung oder einen Rabattcode?**
Rückerstattungen sind ausgeschlossen. Auf der offiziellen Preisseite ist kein Rabattcode hinterlegt; der dort genannte Preis ist der Endpreis. Günstiger wird es nur über den Tarif, nicht über Gutscheine.

**Läuft Unraid auf mehreren Servern mit einer Lizenz?**
Nein, jede Lizenz gilt für einen Server. Für ein zweites Gerät brauchst du eine zweite Lizenz.

## Welche Lizenz du kaufen solltest

Drei Regeln reichen:

- **Höchstens sechs Speichergeräte, jetzt und absehbar:** Starter, 49 US-Dollar. Nur sinnvoll, wenn du sicher bist, dass keine Platte dazukommt.
- **Mehr als sechs Geräte oder Wachstum geplant:** Unleashed, 109 US-Dollar. Das ist der Standardfall.
- **Server bleibt dauerhaft am Netz, du willst länger als vier Jahre Updates:** Lifetime, 249 US-Dollar.

Bist du dir beim Gerätelimit unsicher, starte mit Starter und entscheide nach dem ersten Ausbau. Der spätere Wechsel kostet neun US-Dollar extra, nicht mehr.

Vor dem Klick noch drei Dinge prüfen: Zähle deine Laufwerke inklusive Paritätsplatte und Cache, entscheide bewusst über Sicherheitsupdates, und nutze die 60 Tage Testphase, weil jeder Kauf endgültig ist. Preise sind US-Dollar; je nach Region kommen Steuern oder Umrechnungsgebühren der Bank dazu.

👉 [Jetzt die passende Unraid-Lizenz im Konto auswählen und kaufen](https://account.unraid.net/buy?via=a68991)
