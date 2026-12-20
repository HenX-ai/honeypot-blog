---
layout: post
title: "Spezialisierte Agenten und automatisches Bloggen"
date: 2026-12-10
---

Agenten & Automatisches Bloggen im Homelab!
Ich habe mein Setup um einen spezialisierten Recherche-Agenten erweitert, der gezielt Konzepte ausarbeitet. Der Agent arbeitet in einem isolierten Bereich, was die Sicherheit erhöht und die Umgebung sauber hält. Die fertigen Ergebnisse landen direkt in einem eigenen Discord-Kanal – so habe ich die Ausarbeitungen sofort griffbereit, ohne dass ich manuell Daten hin- und herkopieren muss.
Parallel dazu habe ich den Prozess für meinen Blog automatisiert. Ein n8n-Workflow scannt nun wöchentlich meine Wiki-Änderungen der letzten sieben Tage. Ein lokales LLM erstellt daraus einen anonymisierten Entwurf, während ein Regex-Check zusätzlich sicherstellt, dass keine sensiblen Daten durchrutschen. Erst nachdem ich den finalen Freigabe-Link klicke, wird der Beitrag automatisch auf GitHub Pages veröffentlicht. Das spart massig Zeit und sorgt dafür, dass mein Wiki-Wissen regelmäßig online geht.
