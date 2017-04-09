# Synchronisationsdienste

Früher mal hatte ich Backupsysteme und im lokalen Netz genutzte Speicherbeiche ("Shares").
Aber so ein Setup will gepflegt sein und mit den immer größeren Speichermengen muß man hier
eigentlich ständig nachrüsten und neue Techniken nutzen. Das habe ich "natürlich" nicht getan.
Und so stand ich eine Weile ohne Sicherung auf aktuellem Stand da - bis ich das erste
Synchronisations-Tool fand und so schnell mal eben etwas in's Netz legen konnte und von
anderen Orten auf einen aktuelle, gesicherten Stand zugreifen konnte.

Klar, daß man diesen Komfort dann als Basis für Backup, Verteilung auf alle genutzten Rechner
und gemeinsame Nutzung mit anderen Leuten (Kollegen, Familienmitglieder) ausdehnen will.

Eine harte Bedingung war - es ist immerhin Privatgebrauch: Es darf nichts kosten. Außerdem muß
man sich immer wieder neu Gedanken machen, welche Daten man welchem Anbieter anvertrauen mag. Das
führt dann auch ab und zu dazu, daß man seinen Hauptanbieter wechselt. - Und das wiederum ist
ein weiterer Grund dafür, daß man sich leider noch nicht an einen Anbieter per Vertrag binden mag.

Apropos vertrauen mag: Kein Anbieter, bei dem die Verschlüsselung der Daten nicht für mich
sichtbar auf meinem Rechner erfolgt, kann bei mir in Sachen Vertraulichkeit einen Blumentopf
gewinnen. Wenn man die Daten dann noch im Browser abrufen kann, ist das bequem, sehr hilfreich,
aber für vertrauliches ungeeignet. In diesem Sinne ist meine Einstufung dazu zu lesen. Lösungen
zum Thema Vertraulichkeit in der Cloud schreibe und kommentiere ich an andere Stelle.

Mein Vertrauen zu der Vollautomatik, die solche Systeme bieten wollen, ist durchaus ebenfalls
eingeschränkt. So ist es mir in der Folge wichtig, daß ich den Systemzustand der Software, wie
sie ihn sieht, gut abschätzen kann. Mein Horrorerlebnis war das mittlerweile eingestellte
Zumodrive (http://en.wikipedia.org/wiki/ZumoDrive), bei dem ich Wochenlang nicht bemerkt hatte,
daß Daten gar nicht mehr übertragen wurden. Mit Syncplicity habe ich Sicherungsverluste gehabt
(keine Datenverluste!) - diese aber bemerken können. Bei Sugarsync habe ich gerade kürzlich
erst gelernt, daß es Dateien mit einem bestimmte Namensanfang nicht sichert und bei einigen
anderen Systemen mußte ich einfach hinnehmen, daß ich nicht verstand, wann sie was einmal nicht
aktualisieren wollten.

Eine andere Sache, die ich bemerken mußte: Es ist eine ausgesprochen schlechte Idee, zuviele
Synchronisations-Tools gleichzeitig laufen zu lassen. Sie brauchen dann doch erhebliche
Systemressourcen (wenn man wirklich viele Dateien und ins besondere Verzeichnisse hat) und
stehen sich anscheinend beim Prüfen der Platten auf Änderungen ein wenig im Weg herum.

Und nach fünf Jahren wollte ich mal meine Erfahrungen hier ein wenig zusammenstellen, da es
einiges gibt, was mich betrifft, was Tests und Herstellerseiten nicht erklären.

Für den schnelle Überblick habe ich an einigen Stellen noch Tabellarische Zusammenfassungen
angefügt. Die sind hier aber nur als Grobeinstieg gedacht, ob man das System oder den Text dazu
überhaupt ansehen muß.

Was mache ich?

- Die RIPs der CD Sammlungen werden über die gesamte Familie - jeder mit seinem eigenen
Bereich - gemeinsam genutzt.

- Sicherung bzw. gemeinsame Nutzung verschlüsselter Daten mit daher seltsamen Name.
- Gemeinsame Nutzung von anderen Daten inkl. Management dieses Setups remote durch mich.
- Datensicherung der Familienmitglieder inkl. Management der Sicherung remote durch mich.

Syncplicity

https://www.syncplicity.com/

Kostenloser Speicher: 2GB bis 5GB

Kosten je GB für Zusätzlichen Speicher:

Geschwindigkeit: +

Vertraulichkeit: -

Browserzugriff: +

Mobile Synchronisation: o

Als mein erstes Synchronisations-Tools an seine (kostenlose) Speichergrenze stieß, habe ich mich auf die Suche nach Ergänzungen gemacht. Dabei wurde Syncplicity mit seinen maximal 5GB maximalem Speicher über ein längere Zeit mein Hauptwerkzeug.

Syncplicity hat auch kürzlich den etwas sperrigen Flash-Filebrowser abgelöst und holt damit im Management des Accounts im Browser, wenn man gerade mal nicht am Client sitzen kann, gewaltig auf.

In der Windows Software ist die Statusanzeige über die Synchronisation und eventuelle Probleme die beste und vollständigste von allen Systemen, die ich in Nutzung hatte.

Gesharte Inhate werden immer demjenigen angerechnet, der das Verzeichnis bereitgestellt hat. Im Guten wie im Schlechten kann man so die Quota von anderen Leuten nutzen. - Mal gewollte mal nicht.

Syncplicity ist einer der wenigen Dienste, die eine mobile sychronisation anbieten. So kann man auch in Bereichen ohne Mobilfunkversorgung schnell auf Daten zugreifen.

Es ist bei mir gerade nur nicht aktiv in der Nutzung, weil der Mediaplayer unter iOS aufhört zu spielen, wenn man die Anwendung verläßt. Der Flash-Filebrowser war auch nicht mein Lieblingswerkzeug, aber das ist ja nun behoben.

Sugarsync

https://www.sugarsync.com/

https://www.sugarsync.com/referral?rf=r0g8kxh0of2q&utm_source=website&utm_medium=web&utm_campaign=referral&shareEvent=5831107

Kostenloser Speicher: 5GB bis ?GB

Kosten je GB für Zusätzlichen Speicher:

Geschwindigkeit: o

Vertraulichkeit: -

Browserzugriff: ++

Mobile Synchronisation: +

Sugarsync ist seit längerer Zeit einer meiner Favoriten. Daher fange ich mal mit den Schwächen an: Sugarsync ist nicht der schnellste und die Übersicht über seinen aktuellen Status ist nicht mal eben mit einem Blick auf das Icon und den Tooltip erledigt. Da sind Dropbox und Syncplicity besser. Dafür ist Sugarsync im Hinblick auf alles, was man machen wollen könnte nahe an der Vollständigkeit. (Fast) alle Funktionen sind sowohl per Browser als auch mit der jeweiigen Software (und das gilt auch für die Mobilversionen) nutzbar.

Neben Syncplicity ist Sugarsync in dieser Liste der einzige Dienst, dessen Inhalte man sowohl unter Android als auch iOS wirklich synchronisieren kann. Fast alle anderen Dienste bieten ausgerechnet mobil nur Onlinezugriffe an. Sugarsync ist hier besser als Syncplicity, weil hier die Musik weiterspielt, wenn man die Anwendung wechselt - ganz wie der Mediaplayer, der über iTunes gefüttert wird. Eigentlich eine Selbstverständlichkeit...

Die Einstellmöglichkeiten in den Mobilanwendungen sind am weitreichendsten. Unter iOS fehlt lediglich die Option, nur im W-LAN automatisch zu synchronisieren. Unter Android kann ich leider Ordner, die andere mit mir gemeinsam nutzen, nicht an beliebigen Platz (wichtig, für die Nutzund einer Speicherkarte!) einrichten. Diese Einschränkung hatte bis Anfang 2013 auch einmal die Windows Anwendung. Dort ist es nur noch so, daß ein Ordner, der im Netz "A" heißt auch auf der Platte "A" heißen muß - wo er liegt, ist nun aber frei. Und: Ja, das kann man brauchen. wenn Alice und Bob Dateien gemeinsam Nutzen, will Bob den Ordner evtl. "zu Alice" nennen und Alice ihn "für Bob".

Apropos automatisch synchronisieren: Das klappt bei mir auf allen Mobilgeräten nicht. - Anderen geht es da aber anscheinend anders.

Gesharte Inhate werden immer demjenigen angerechnet, der das Verzeichnis bereitgestellt hat. Im Guten wie im Schlechten kann man so die Quota von anderen Leuten nutzen. - Mal gewollte mal nicht.

Dropbox

Kostenloser Speicher: 2GB bis ?GB

Kosten je GB für Zusätzlichen Speicher:

Geschwindigkeit: ++

Vertraulichkeit: -

Browserzugriff: +

Mobile Synchronisation: -

Dropbox gilt irgendwie immer als das Original und ist wohl wirtschaftlich der Platzhirsch. Daher brauche ich nicht auch noch darüber zu schreiben.

Nachteilig an Dropbox ist, daß man hier nur einen (Basis-)Ordner synchronisieren kann. Man kann sich aber im allgemeinen damit einrichten.

Gesharte Inhalte werden immer allen Nutzern auf die Quota angerechnet. Wer viel Speicher hat kann als Mitnutzer mit weniger Speicher "plattmachen":

Wuala

Kostenloser Speicher: 5GB

Kosten je GB für Zusätzlichen Speicher:

Geschwindigkeit: --

Vertraulichkeit: o

Browserzugriff: -

Mobile Synchronisation: -

Wuala tritt mit einem wichtigen Versprechen auf, das sonst nur noch Teamdrive anbietet. Die Daten werden schon bei mir auf dem Rechner verschlüsselt. Da sie keinen Browserzugriff anbieten, der sicherlich ein großer Marketingvorteil wäre, sondern eben nur das Java-Programm von jedem Browser aus startbar ist, wird da etwas dran sein. Prüfen konnte ich es nicht.

Google Drive

Kostenloser Speicher: 5GB

Kosten je GB für Zusätzlichen Speicher:

Geschwindigkeit: +

Vertraulichkeit: --

Browserzugriff: +

Das Google Drive habe ich eigentlich nur genutzt, weil es schon da war. Wenn man bei Google registriert ist, ist es ein kleiner Schritt. Wenn man die Google Documents nutzt eigentlich keiner mehr. Da es für viele andere Tools als Backend angeboten wird, habe ich ihm eine Chance bei uns gegeben. Leider war die synchronisierung teilweise bei uns nicht zuverlässig. Es blieben Dateiänderunge bis zu einem Neustart unberücksichtigt. Zusammen mit einer Boxcryptor Version unter Windows konnte ich Verzeichnisse nicht mehr löschen. Aber sonst...

MegaCloud

https://www.megacloud.com/

http://www.megacloud.com/referrals/2/ec8bf1cc95c781448c8261c71eda860a?1359015165

Kostenloser Speicher: 8+8GB bis ?+8GB

Kosten je GB für Zusätzlichen Speicher:

Geschwindigkeit: o

Vertraulichkeit: -

Browserzugriff: +

Auf MegaCloud bin ich gestoßen, weil ich immer mehr Daten in die Synchronisation aufnehmen wollte, dabei aber nicht die Anzahl der laufenden Programme immer weiter erhöhen wollte. (s.o.) Da klingen 8GB plus Bonusspeicher sehr interessant.

Leider gelang es mir nicht, die MegaCloud mit meinen Testdaten zu befüllen. Weder viele kleine Datein noch wenige sehr große Dateien konnte ich in das System bringen. Der Support hat sich des Anliegens angenommen, aber als der erste Aufschlag war "Versuchen sie es in Ruhe noch einmal", habe ich dem System leider keine zweite Chance gegeben. An andere Stelle mußte ich hören, daß das Problem nicht nur mit dem Synchronisations-Tools besteht sondern auch in der Backup-Komponente. Dabei ist es eine sehr gute Idee, diese direkt mit anzubieten.

MegaCloud fordert ein wenig penetrant dazu auf, das "Social Life in Sync" zu bringen, indem man den Account mit Facebook verbindet. Irgendwie nicht was, was ich gerne machen. Auch der Android Client erinnert mich jeden morgen liebevoll mit einer Fehlermeldung daran, daß ich ihn noch habe. Grund des "Fehlers" kann nur sein, daß ich mein Telefon angeschaltet habe.

Memopal

Kostenloser Speicher: 3GB

Kosten je GB für Zusätzlichen Speicher:

Geschwindigkeit: --

Vertraulichkeit: -

Browserzugriff: +

Neben dem, was hier wirklich - und meist über längere Zeit aber nicht notwendig mt der aktuellsten Version  - genutzt wurde, gibt es natürlich noch ein Reihe von anderen Synchronisierungstools, der wenigstens Erwähnung verdienen:

AeroFS

Amazon Cloud Drive

Das Amazon Drive bietet der "Papierform" nach das, was auch andere bieten: Synchronisierung mit dem PC, 5GB frei, ein bißchen was für die Mobilgeräte. Es gab also für mich einfach keine Notwendigkeit, das Tool genauer unter die Lupe zu nehmen, weil es an keiner Stelle mehr bot als andere.

Drive On Web

Bei Drive On Web habe ich mich immerhin registriert. Die 3GB Speicher zum ausprobieren sind dabei weniger als bei viele anderen, aber man kann das Laufwerk auf einfach per WebDAV einbinden. Da ich dafür andere Tools zur Verfügung habe, ist das eine Charmante Lösung. Im Gegensatz zu Memopal funktioniert das WebDAV hier wirklich einfach so - ohne Einschränkungen.

Mediencenter

Kostenloser Speicher: 25GB

Kosten je GB für Zusätzlichen Speicher:

Geschwindigkeit: -

Vertraulichkeit: -

Browserzugriff: +

Mobile Synchronisation: -

Das Telekom Mediencenter hat genau einen Vorteil: Viel Speicher. Das Web-Frontend sieht ganz brauch bar aus, ist aber nicht auf dem Stand, den Dropbox, Syncplicity und Sugarsync bieten. Die Dateibertragung erschien erstaunlich langsam.

Ubuntu One

Kostenloser Speicher: 5GB

Kosten je GB für Zusätzlichen Speicher:

Vertraulichkeit: -

Browserzugriff: +

Ubuntu One hatte ich vor geraumer Zeit mal in Nutzung. Aber leider war die Software unter Windows nicht so bequem nutzbar, wie andere Dienste, die ich schon hatte, und sehr wichtig: Ich wußte nie so genau, ob alle Synchronisationen durchgelaufen waren. Daher ist es bei einem Rechnerwechsel nicht mehr auf die Platte gekommen. Für Linux- Benutzer sieht die Bewertung eventuell anders aus.
