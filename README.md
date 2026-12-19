# ha-public-transport-vbb

[![Stars](https://img.shields.io/github/stars/404GamerNotFound/HA-Public-Transport-VBB?style=for-the-badge&logo=github&logoColor=white&label=Stars&color=blue)](https://github.com/404GamerNotFound/HA-Public-Transport-VBB/stargazers)
[![Sponsors](https://img.shields.io/github/sponsors/404GamerNotFound?style=for-the-badge&logo=github&logoColor=white&label=Sponsors&color=blue)](https://github.com/sponsors/404GamerNotFound)
[![PayPal](https://img.shields.io/badge/PayPal-ME-blue?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/TonyBrueser)
[![Revolut](https://img.shields.io/badge/Revolut-ME-blue?style=for-the-badge&logo=revolut&logoColor=white)](https://revolut.me/tony1995)

Home Assistant integration for public transport departures in Berlin-Brandenburg (VBB).

## Availability

The integration provides data for stops served by the Verkehrsverbund Berlin-Brandenburg and is therefore only relevant for installations located in Germany.

<!-- ha-marketplace:exclude-start -->
## Installation via Marketplace / HACS

[![Open in Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=404GamerNotFound&repository=ha-public-transport-vbb&category=integration)

Open the link to add this repository to the Marketplace (Home Assistant 2026.11 or newer) or HACS (older versions). Alternatively, add `404GamerNotFound/ha-public-transport-vbb` as a custom repository of type Integration. Install **VBB Public Transport**, restart Home Assistant, then go to **Settings → Devices & Services → Add Integration**.
<!-- ha-marketplace:exclude-end -->

The integration requires Home Assistant 2024.12 or newer.

## Languages

- [Deutsch](README.de.md)
- [English](README.en.md)
- [Français](README.fr.md)
- [Español](README.es.md)
- [Polski](README.pl.md)

## Konfiguration

Nach der Installation kann die Integration über die Benutzeroberfläche
konfiguriert werden. Gehe zu **Einstellungen → Geräte & Dienste → Integration
hinzufügen** und wähle **VBB Public Transport** aus. Gib die gewünschte
Haltestellen-ID (z. B. `900000003201` für Berlin Hauptbahnhof) sowie einen
Namen an. Zusätzlich können die Abfragezeitspanne (`duration` in Minuten) und
die maximale Anzahl an Ergebnissen (`results`) eingestellt werden.

Für jede Linie und Zielrichtung an der Haltestelle wird ein eigener Sensor
angelegt (z. B. `S7 S Strausberg`). Der Sensor zeigt die Zeit der nächsten
Abfahrt als Zustand an. Weitere Abfahrten werden als Attribut `departures`
bereitgestellt. Zusätzlich werden Informationen zur Haltestelle wie
`latitude` und `longitude` als Attribute bereitgestellt.

## Hinweise

Die Integration verwendet die öffentliche API unter
`https://v6.vbb.transport.rest/` (Fallback: `v5`). Für die Verwendung ist eine
funktionierende Internetverbindung erforderlich.

Alle Sensoren einer Haltestelle teilen sich **einen** API-Abruf pro
Update-Intervall (Standard: 5 Minuten). Fährt die angezeigte Verbindung ab,
springt der Sensor sofort auf die nächste – ohne zusätzliche Anfrage.
Intervall, Zeitraum, Ergebnisanzahl und Verkehrsmittel lassen sich nachträglich
über **Konfigurieren** ändern. Der Sensorwert ist die Echtzeit-Abfahrt
(inkl. Verspätung); die Fahrplanzeit steht im Attribut `planned_when`.
Ausgefallene Fahrten werden nicht angezeigt.

Standardmäßig werden die Abfahrten für 120 Minuten im Voraus und maximal 100
Ergebnisse abgefragt. Diese Werte lassen sich in der Konfiguration anpassen.

## Autor

Dieses Repository wurde von [404GamerNotFound](https://github.com/404GamerNotFound) (Tony Brüser) erstellt.

## Support

If you find this project helpful, you can support it via PayPal: [paypal.me/TonyBrueser](https://www.paypal.com/paypalme/TonyBrueser)
