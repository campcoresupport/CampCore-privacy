Datenschutzerklärung für die mobile App „CampCore“
Diese Datenschutzerklärung informiert Sie über die Art, den Umfang und den Zweck der Verarbeitung von personenbezogenen Daten innerhalb unserer mobilen App CampCore (nachfolgend „App“ genannt). Die App dient dem Lagermanagement sowie der Organisation und Koordination von Ferienlagern und Gruppenaktivitäten.

Diese Erklärung erfüllt die datenschutzrechtlichen Anforderungen der Verordnung (EU) 2016/679 (Datenschutz-Grundverordnung – DSGVO) sowie die Richtlinien für die Veröffentlichung im Google Play Store (mit Priorität) und im Apple App Store.

1. Verantwortlicher für die Datenverarbeitung
Verantwortlich für die Erhebung, Verarbeitung und Nutzung Ihrer personenbezogenen Daten im Sinne der DSGVO ist:

Jakob Stams
Büschen 11
41334 Nettetal, NRW
Deutschland

Kontakt:
E-Mail: CampCore.Support@gmail.com

2. Geltungsbereich und Altersbeschränkung
Diese Datenschutzerklärung gilt für die Nutzung der App CampCore auf mobilen Endgeräten.

Altersstruktur & Zielgruppe:
Die App is grundsätzlich für alle Altersgruppen freigegeben. Realistischerweise sind die aktiven Nutzer der App (wie Leiter, Vorstände, Betreuer und ältere Teilnehmer) jedoch 16 Jahre oder älter. Falls Personen unter 16 Jahren personenbezogene Daten in der App eingeben, sollte dies im Einvernehmen mit den Erziehungsberechtigten geschehen.

3. Kategorien verarbeiteter personenbezogener Daten, Zwecke und Rechtsgrundlagen
Wir verarbeiten personenbezogene Daten unserer Nutzer nur, soweit dies zur Bereitstellung einer funktionsfähigen App sowie zur Erfüllung unserer vertraglichen und organisatorischen Aufgaben erforderlich ist.

A. Kontodaten (Erforderlich für Registrierung und Anmeldung)
Um die App nutzen zu können, müssen Sie ein Benutzerkonto erstellen oder sich anmelden. Hierbei werden folgende Daten erhoben und verarbeitet:

E-Mail-Adresse: Erfasst bei Registrierung, Anmeldung oder Passwort-Zurücksetzung (src/pages/Login.jsx, Register.jsx). Dient der Verifizierung und Identifikation.
Passwort (gehasht): Erfasst bei der Registrierung/Passwort-Zurücksetzung zur sicheren Authentifizierung.
Vollständiger Name: Gespeichert im Base44-User-Profil zur Anzeige innerhalb des Teams und der Zuordnung von Aufgaben.
Google-Profildaten (bei Google Sign-In / OAuth): Falls aktiviert und vom Nutzer ausgewählt, erhalten wir von Google Ihre E-Mail-Adresse, Ihren Namen und Ihre Google-ID, um eine vereinfachte Anmeldung zu ermöglichen.
Rechtsgrundlage: Art. 6 Abs. 1 lit. b DSGVO (Vertragserfüllung).

B. Profil- und Einstellungsdaten (Freiwillige Angaben)
Innerhalb des Profils (base44/entities/User.jsonc) können Nutzer optionale Informationen und Einstellungen hinterlegen:

Anzeigenname (display_name): Zur anonymisierten oder personalisierten Darstellung in Teambereichen und Chats.
Rolle (z. B. admin, leiter, is_lagerleitung, is_vorstand): Zur Festlegung von In-App-Berechtigungen und Steuerungsfunktionen.
Benachrichtigungseinstellungen & App-Zustand: Speicherung von Einstellungen wie seen_tutorials, tutorials_role oder last_seen_info zur personalisierten App-Führung.
Rechtsgrundlage: Art. 6 Abs. 1 lit. b DSGVO (Vertragserfüllung) bzw. Art. 6 Abs. 1 lit. f DSGVO (berechtigtes Interesse an einer fehlerfreien und optimierten App-Bedienung).

C. Gesundheitsbezogene Daten (Krankmeldungen - Besonders schützenswert nach Art. 9 DSGVO)
In der App können Krankmeldungen (SickReport) erfasst werden, um den Betreuungs- und Pflegeablauf während eines Ferienlagers zu koordinieren. Da es sich hierbei um sensible Gesundheitsdaten handelt, gelten verschärfte Schutzmaßnahmen:

Verarbeitete Daten: Vorname der kranken Person (es werden bewusst keine Nachnamen für Krankmeldungen erfasst), Symptombeschreibung, zuständige Betreuungsperson, voraussichtliche Genesung sowie der Status (krank/genesen) (base44/entities/SickReport.jsonc).
Zweck: Koordination der medizinischen Erstversorgung, Betreuung und organisatorische Planung während des Lagers.
Rechtsgrundlage & Einwilligung: Die Verarbeitung erfolgt auf Grundlage Ihrer ausdrücklichen Einwilligung gemäß Art. 9 Abs. 2 lit. a DSGVO. Vor dem Absenden einer Krankmeldung muss der meldende Nutzer über ein aktives Kontrollkästchen (Opt-In / Checkbox) die Einwilligung zur Verarbeitung dieser Daten erteilen.
Widerrufsrecht: Sie haben das Recht, diese Einwilligung jederzeit mit Wirkung für die Zukunft zu widerrufen. Wenden Sie sich hierzu bitte an die oben genannten Kontaktdaten des Verantwortlichen. Nach Widerruf werden die Daten unverzüglich gelöscht.
Datensparsamkeit & Löschung: Zur Minderung des Risikos werden Krankmeldungen rein unter Verwendung des Vornamens verarbeitet. Diese Daten werden schnellstmöglich, spätestens jedoch mit dem offiziellen Ende des jeweiligen Lagers, vollständig und unwiderruflich gelöscht.
D. Nutzergenerierte Inhalte (In-App-Daten zur Organisation)
Zur Erfüllung der App-Funktionen können Nutzer folgende Daten eingeben und verarbeiten:

Aufgaben & Zuständigkeiten (TodoItem / TaskGroup): Aufgabentitel, Beschreibungen, Fälligkeiten, Erinnerungs-Intervalle sowie zugewiesene Personen/Gruppen-IDs.
Anwesenheit & Planung (Absence & Appointment): Name der abwesenden Person, Abwesenheitsgrund, Abwesenheitszeitraum sowie Zusagen/Absagen zu Terminen.
Kommunikation (ChatMessage & Broadcast): Nachrichteninhalte und Autor-Name im internen Chat sowie Broadcast-Popup-Meldungen des Vorstands/der Lagerleitung am App-Start.
Fotos & Videos (Photo): Hochgeladene Mediendateien, Name des Uploaders sowie das Aufnahmedatum (wird zur chronologischen Sortierung automatisch aus den EXIF-Metadaten der Bilddatei ausgelesen).
Dateien (SharedFile): Hochgeladene Dokumente und Name des Uploaders.
Beschaffungswünsche (ProcurementRequest / Wish): Name des Antragstellers, Begründung, geschätzte Kosten und die getroffene Entscheidung inklusive Entscheider-Name zur Budgetverwaltung.
Zuständigkeitsbereiche (ResponsibilityArea): Themenbereichs-Namen, Keywords/Synonyme und zugeordnete Personen.
In-App-Benachrichtigungen (Notification): Titel und Inhalt von systeminternen Benachrichtigungen (base44/entities/Notification.jsonc), die zur Erinnerung an Fristen oder neue Aufgaben auf den Base44-Servern gespeichert werden.
Rechtsgrundlage: Art. 6 Abs. 1 lit. b DSGVO (Vertragserfüllung zur Bereitstellung der App-Funktionen).

4. Lokale Datenspeicherung (Gerätespeicher)
Zur Gewährleistung der Offline-Funktionalität der App werden bestimmte Daten lokal auf Ihrem Endgerät im localStorage (src/lib/offlineDb.js) gespeichert:

Offline-Warteschlange (campcore:offline-queue): Speichert In-App-Aktionen temporär, wenn keine Internetverbindung besteht, um sie bei bestehender Verbindung automatisch mit dem Server zu synchronisieren.
Entity-Zwischenspeicher (campcore:cache:*): Ermöglicht die Anzeige von Inhalten und Profilen im Offline-Modus.
Rechtsgrundlage: Art. 6 Abs. 1 lit. f DSGVO (berechtigtes Interesse an der Gewährleistung der Offline-Nutzbarkeit). Sie können diese lokalen Cache-Daten jederzeit über die App-Einstellungen Ihres Betriebssystems (Browser-Cache / App-Daten löschen) entfernen.

5. Drittanbieter, Hosting und Datenübermittlung
Um die App bereitzustellen, arbeiten wir mit ausgewählten Dienstleistern zusammen, die Daten in unserem Auftrag verarbeiten (Auftragsverarbeiter):

Base44 (Backend & Hosting)

Funktion: Hosting der Datenbank, Benutzerauthentifizierung (Auth), Server-Infrastruktur, Datenbank-Verwaltung, Verwaltung von In-App-Notifications und E-Mail-Versand (über integrierte SendEmail-Dienste).
Daten: Alle in der App erfassten Kontodaten, Einstellungen und nutzergenerierten Inhalte werden auf den Servern von Base44 verarbeitet.
Rechtsgrundlage: Art. 6 Abs. 1 lit. b DSGVO (Vertragserfüllung) i.V.m. einem Vertrag zur Auftragsverarbeitung (AVV) gemäß Art. 28 DSGVO.
Google (Google Sign-In / OAuth)

Funktion: Ermöglicht die optionale Registrierung und Anmeldung mit Ihrem Google-Konto.
Daten: Google-ID, E-Mail-Adresse, Google-Profilname.
Rechtsgrundlage: Art. 6 Abs. 1 lit. a DSGVO (Einwilligung des Nutzers durch aktive Auswahl des Google-Logins).
Firebase Cloud Messaging (Google - Push-Benachrichtigungen)

Funktion: Zustellung von System- und Push-Benachrichtigungen in Echtzeit an Ihr Endgerät (z. B. bei neuen Chat-Nachrichten oder zugewiesenen Aufgaben).
Daten: Eine anonymisierte Geräte-Token-ID (Push-Token) zur Zuordnung des Geräts. Nachrichteninhalte werden hierbei nicht dauerhaft bei Firebase gespeichert.
Rechtsgrundlage: Art. 6 Abs. 1 lit. f DSGVO (berechtigtes Interesse an der Bereitstellung von Echtzeit-Meldungen).
Web Notification API

Funktion: Lokale Steuerung von Push-Meldungen im Betriebssystem des Endgeräts (src/hooks/usePushNotifications.js).
Daten: Erfolgt rein lokal auf dem Gerät. Keine Übermittlung an externe Server.

6. Speicherdauer und Löschfristen
Wir halten uns an die Grundsätze der Datenvermeidung und Datensparsamkeit. Ihre Daten werden nur so lange gespeichert, wie es für die Erfüllung der genannten Zwecke erforderlich ist:

Kontodaten: Werden dauerhaft gespeichert, bis Sie Ihr Benutzerkonto aktiv löschen (Base44-Verwaltung).
Campbezogene, nicht-anonymisierte Daten (z. B. Todos, Abwesenheiten, Chats, hochgeladene Dateien/Fotos, In-App-Notifications): Werden automatisch 14 Tage nach dem offiziellen Ende des jeweiligen Lagers vollständig und unwiderruflich gelöscht.
Gesundheitsbezogene Krankmeldungen (SickReport): Werden rein mit Vornamen auf Basis einer Einwilligung erfasst und schnellstmöglich, spätestens jedoch direkt zum Ende des Lagers, gelöscht. Bei einem Widerruf der Einwilligung erfolgt die Löschung unverzüglich.
Lokale Cache-Daten auf Ihrem Gerät: Verbleiben im lokalen Speicher (localStorage), bis Sie den App-Cache über Ihre Geräteeinstellungen leeren oder die App deinstallieren.

7. Besondere Anforderungen von Google Play und Apple App Store
<div id="kontoloeschung"></div>

## 7a. Anleitung zur Kontolöschung und Datenlöschungsanfragen (Data Deletion Request)

Gemäß den Richtlinien von Google Play und dem Apple App Store bieten wir Ihnen einen einfachen Weg, die Löschung Ihres Kontos und aller damit verbundenen personenbezogenen Daten zu veranlassen.

### 1. Wie kann ich die Löschung anfordern?
Sie haben zwei Möglichkeiten, Ihr Konto und Ihre Daten löschen zu lassen:
* **Option A (In-App):** Öffnen Sie die **CampCore-App**, navigieren Sie zu Ihren Profileinstellungen und wählen Sie den Button **„Konto löschen“**. Die Löschung wird sofort verarbeitet.
* **Option B (Über das Web - ohne App-Zugriff):** Falls Sie die App bereits deinstalliert haben oder keinen Zugriff mehr darauf besitzen, können Sie die Löschung formlos per E-Mail anfordern. Senden Sie dazu eine E-Mail mit dem Betreff **„Konto löschen – CampCore“** und der Angabe Ihrer registrierten E-Mail-Adresse an:
  📧 **CampCore.Support@gmail.com**

### 2. Welche Daten werden gelöscht?
Sobald Sie die Löschung anfordern, werden folgende Daten **vollständig, unwiderruflich und innerhalb von maximal 14 Tagen** von den Base44-Servern gelöscht:
* Ihre **Kontodaten** (Name, E-Mail-Adresse, gehashtes Passwort, Google-ID)
* Ihre **Profileinstellungen** und In-App-Berechtigungen
* Ihre **In-App-Benachrichtigungen** und Benachrichtigungs-Tokens
* Alle von Ihnen erstellten **Krankmeldungen (SickReports)** (sofern diese nicht bereits gelöscht wurden)

### 3. Welche Daten werden vorübergehend aufbewahrt?
* **Lagerbezogene Gemeinschaftsdaten:** Beiträge im internen Chat, zugewiesene Aufgaben (Todos) oder von Ihnen hochgeladene Fotos/Dateien verbleiben im Sinne der Lagerorganisation maximal **14 Tage nach dem offiziellen Ende des jeweiligen Lagers** auf dem Server, um den Ablauf für die restliche Gruppe nicht zu stören. Danach werden sie ebenfalls automatisch und unwiderruflich gelöscht.
* **Gesetzliche Aufbewahrungspflichten:** Es bestehen keine gesetzlichen oder steuerlichen Aufbewahrungspflichten für die App-Nutzungsdaten.
Warum dieser Code? Das <div id="kontoloeschung"></div> 
Diese Datenschutzerklärung erfüllt die Richtlinien der App-Stores für Veröffentlichungen:

Gesundheitsdaten: Diese Datenschutzerklärung deklariert die Erfassung von gesundheitsbezogenen Daten (Krankmeldungen) transparent in einem separaten Abschnitt (Abschnitt 3.C) und beschreibt das strenge Einwilligungsverfahren, enge Löschfristen und die Datenminimierung (nur Vorname).
Kontolöschung: Sie haben jederzeit das Recht und die Möglichkeit, die Löschung Ihres Kontos direkt in der App zu veranlassen (gemäß den Richtlinien von Apple und Google zur In-App-Kontolöschung).
Zugriff auf Medien (Fotos/Dateien): Die App greift auf den Gerätespeicher zu, um Ihnen den Upload von Fotos und Dokumenten zu ermöglichen. Diese Daten werden ausschließlich für den von Ihnen gewählten Zweck (z. B. In-App-Galerie oder Dateifreigabe) verarbeitet.
8. Ihre Betroffenenrechte (DSGVO)
Als betroffene Person haben Sie nach der DSGVO folgende Rechte gegenüber dem Verantwortlichen:

Recht auf Auskunft (Art. 15 DSGVO): Sie können Auskunft darüber verlangen, ob und welche personenbezogenen Daten wir von Ihnen verarbeiten.
Recht auf Berichtigung (Art. 16 DSGVO): Sie können die unverzügliche Berichtigung unrichtiger oder Vervollständigung Ihrer Daten verlangen.
Recht auf Löschung („Recht auf Vergessenwerden“ - Art. 17 DSGVO): Sie können die Löschung Ihrer personenbezogenen Daten verlangen, sofern kein gesetzlicher Aufbewahrungsgrund entgegensteht.
Recht auf Einschränkung der Verarbeitung (Art. 18 DSGVO): Sie können unter bestimmten Voraussetzungen die Einschränkung der Datenverarbeitung verlangen.
Recht auf Datenübertragbarkeit (Art. 20 DSGVO): Sie haben das Recht, Ihre Daten in einem strukturierten, gängigen und maschinenlesbaren Format zu erhalten.
Recht auf Widerspruch (Art. 21 DSGVO): Sie können der Verarbeitung Ihrer Daten, die auf Grundlage eines berechtigten Interesses (Art. 6 Abs. 1 lit. f DSGVO) erfolgt, jederzeit widersprechen.
Recht auf Widerruf von Einwilligungen (Art. 7 Abs. 3 DSGVO): Einmal erteilte Einwilligungen (z. B. für den Google-Login oder die Krankmeldungen) können Sie jederzeit mit Wirkung für die Zukunft widerrufen.
Beschwerderecht bei einer Aufsichtsbehörde (Art. 77 DSGVO): Sie haben das Recht, sich bei einer Datenschutz-Aufsichtsbehörde über die Verarbeitung Ihrer personenbezogenen Daten durch uns zu beschweren.
Stand dieser Datenschutzerklärung: August 2026
