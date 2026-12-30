# Oravio: Webportal für Arztpraxen

Arztpraxen jonglieren Termine, Wartelisten, Rezeptwünsche und Dokumente oft in getrennten Systemen. Oravio bringt das in einem Portal zusammen: ein Bereich für das Praxisteam, ein eigener Bereich für Patienten.

![Dashboard mit Demodaten](dashboard.png)

## Was das Portal kann

- **Praxisbereich:** Kalender, Warteliste, Patienten, Rezeptanfragen, Rechnungen und Berichte
- **Patientenbereich:** Termine buchen, verschieben und absagen, Dokumente hochladen, Anmeldung per SMS-Code
- **Mehrere Praxen:** Jede Praxis sieht nur ihre eigenen Daten. Die Trennung sitzt direkt in der Datenbank.
- **Rollen:** Admins, Manager und Mitarbeitende haben unterschiedliche Rechte.

## Wie es gebaut ist

| Bereich | Einsatz |
| --- | --- |
| Portal | Next.js, React, TypeScript |
| Daten | PostgreSQL |
| Anbindungen | Twilio, Microsoft, Google Calendar, Stripe, Amazon SES, Gemini |

## Wie es entstanden ist

Ich bin kein Programmierer. Was gebaut wird und wie es funktionieren soll, habe ich entschieden. Den Code hat Claude Code geschrieben: rund 160.000 Zeilen, darin über 3.200 automatische Tests.

## Warum es nicht mehr läuft

Mehrere Praxen wollten ein Angebot. Ich konnte aber nicht belastbar nachweisen, dass das System die Datenschutzanforderungen für Gesundheitsdaten erfüllt. Deshalb habe ich das Projekt im Mai 2026 beendet. Das Portal ist ein Prototyp geblieben.

**Was ich daraus mitnehme:** Die schwierigste Frage gehört an den Anfang. Heute würde ich zuerst den Datenschutz klären und erst danach bauen.

## Code

Der Code ist nicht öffentlich. Ich zeige ihn gern im Gespräch.

Noah Mohm · [LinkedIn](https://linkedin.com/in/noah-mohm)
