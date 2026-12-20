---
layout: post
title: "Lokale KI und der erste eigene Assistent"
date: 2026-11-10
---

Meine neue KI-Assistentin NINA ist am Start!
Ich habe mein Homelab ein Stück weit „intelligenter“ gemacht. Statt auf externe APIs zu setzen, lasse ich meine Sprachmodelle jetzt komplett lokal auf meinem Homeserver laufen. Mit Ollama habe ich die Basis für Text-, Code- und Reasoning-Aufgaben geschaffen, damit die Daten das Haus nicht verlassen müssen. Damit die Kommunikation flüssig läuft, habe ich eine Node.js-Bridge gebaut, die meinen privaten Discord-Server direkt mit n8n verbindet.
Das Herzstück des Ganzen ist NINA, mein neuer zentraler Orchestrator-Assistent. Sie ist nicht bloß ein Chatbot, sondern kann aktiv mitarbeiten: Sie liest das Systemwiki aus, um Dokumentationen zu verstehen, pflegt Projektseiten und trägt neue Aufgaben direkt in meine To-Do-Liste ein. Um die Sicherheit zu gewährleisten, hat sie strikt keine Löschrechte – sie soll mir die Arbeit abnehmen, aber nichts unwiederbringlich entfernen. Es ist ein cooles Gefühl, eine KI zu haben, die die interne Logik meines Setups wirklich versteht.
