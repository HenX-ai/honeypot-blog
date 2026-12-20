---
layout: post
title: "Grunddienste, Wissensbasis und Backup"
date: 2026-10-20
---

Ordnung im Homelab: Docker, Wiki und Backup
Ich habe meine Docker-Infrastruktur ordentlich aufgeräumt. Früher war das Verwalten der Container oft etwas mühsam, aber mit Dockge habe ich jetzt eine saubere grafische Oberfläche für alle meine Compose-Stacks. Das macht das tägliche Arbeiten viel entspannter, weil ich die Übersicht behalte und Anpassungen schneller vornehmen kann, ohne ständig in der Konsole suchen zu müssen.
Ein großes Thema war auch die Organisation meiner Informationen. Ich habe SilverBullet als mein zentrales Markdown-Wiki etabliert. Es dient mir jetzt als zentrale Wissensbasis für meine gesamte Systemdokumentation, alle anstehenden Aufgaben und laufenden Projekte. Alles ist an einem Ort gebündelt, was mir extrem hilft, den Überblick über meine verschiedenen Setups zu behalten.
Damit ich nachts ruhig schlafen kann, habe ich zusätzlich ein automatisiertes Backup-System eingeführt. Meine Stacks, Wiki-Notizen und Workflow-Exporte werden jeden Abend automatisch in ein privates Backup-Repo geschoben. Dank einer sauberen Konfiguration bleiben dabei natürlich sensible Daten wie Datenbanken oder Zugangsdaten komplett außen vor, damit die Sicherheit gewahrt bleibt.
