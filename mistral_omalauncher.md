#  Omalauncher Mistral Widget

## Zielsystem: Omalauncher auf Android

Binde die Anweisungen aus @~/AGENTS.md ein
## Projektziel

Das Ziel des Projektes ist ein Widget fuer Omalauncher zu entwickeln das es ermoeglicht
Mittels eines Drucks auf einen Button einen Sprachbefehl oder eine Frage per Voice Input,
(eigener TTS Service) an den Mistral Agent zu schicken, es soll auh moeglich sein ueber
einen zweiten Button Bilder an den Agent zu schicken. Wenn eine Sitzung ueber den Knopfdruck
gestartet wurde soll das Widget in einen Fullscreen Modus wechseln in dem weitere Rueckfragen
entweder per Druck auf ein Mikrofon Icon oder per Chat Nachricht hinzugefuegt werden koennen.
Es soll eine Nutzungsstatistik der Verbrauchten Tokens / verfuegbarer Rest im Widget zu sehen
sein.

## Einschraenkungen / Hinweise

Der Mistral API Key soll nicht in einer Umgebungsvariable gespeichert werden, da dies mit 
der Funktionalitaet von vibe-cli bzw. dem darin hinterlegten Abo kollidiert. 
