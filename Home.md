# Telerix Dokumentation

## Wie kann ich zur Weiterentwicklung von Telerix beitragen?

Wenn du **C, PHP** oder **Bashskripte** programmieren kannst, oder dich mit **Asterisk, HTML, CSS** oder **Regex** auskennst, kannst du dich gern im öffentlichen Repository an der Entwicklung beteiligen.

Wenn du mich kennst, kannst du gerne auch Verbesserungsvorschläge und Kritik weitergeben.

## Was wird im Moment entwickelt?
* Es werden Bugfixes an der aktuellen Version vorgenommen.

## Welche Funktionen und Ziele stehen noch auf der ToDo-Liste?
* Ein unterbrechungsfreier Stream, bei dem im Falle eines aussetzenden Internet-Livestreams Stille gesendet wird.
  Darauf aufbauend soll ein Wechsel des Internetstreams möglich sein, ohne alle Anrufer auflegen zu müssen.
* Ein seperater Lautstärkeregler mit dem, bei zu lauten Internetstreams, die Lautstärke vermindert werden kann.

## Ideen
Ideen werden noch überprüft bevor sie auf die ToDo-Liste kommen oder verworfen werden.
* Telerix Version - die sicher auf einem normalen vServer läuft. (Abspielen mit Python MP3 Decoder Lib implementieren!)
* Einstellbare Ansage am Beginn
* Aktivierbarer Sicherheitspin, der von den Anrufern dann vor der Einwahl eingegeben werden muss.
* Aktivierbare automatische Ablehnung von anonymen Anrufern, ggf. mit einer Ansage.
* Anrufer Whitelist nur bekannte Nummern aus der Nummerverwaltung werden durchgelassen.
  Optinal werden unbekannte Anrufer zur Überprüfung an ein SIP-Softphone weitergeleitet,
  wo sie nach einer manuellen Kontrolle in den Stream kommen oder aufgelegt werden können.
* Anzeige des aktuellen Traffic durch Asterisk im Webinterface.
* Eine Möglichkeit mehrere Telerix-Server zusammenzuschalten. Sobald einer seine Kapazitätsgrenze erreicht hat,
  soll für weitere Anrufer eine andere Nummer angesagt werden, bei der noch Kapazitäten da sind.
* Eine Möglichkeit das nach der Aktivierung eine Remoteverwaltung möglich ist.
* Eine Möglichkeit mehrere Rufnummern und Streams hinzuzufügen und inividuell zu routen.
* Checkmk Monitoring
* Monitoring mit Werten für 
1.Asterisk Telefonserver (Welche Dienste / Prozesse aus dem Asterisk Kern sind Betriebsrelevant?)
2.Überwachung der Verbindung zum Icecast-Stream (Das die Verbindung vorhanden ist)
3.SIP Registrierung  -> OK
4.Übermittlung des Anrufer-Zählers für Statistik-Zwecke. Denn CMK hat ein sehr mächtiges Grafen und Reporting-Tool Onboard.
 