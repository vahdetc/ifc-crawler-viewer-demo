[English](README.md)

# IFC AI Viewer – Demo

> Demo eines IFC-Viewers, der natürliche Sprache mit 3D-Interaktion kombiniert  

---

## Demo

**Chat → Viewer-Interaktion**  
Dieses GIF zeigt, wie über den Chat Elemente gefiltert und direkt im 3D-Viewer ausgewählt / isoliert werden

![Chat Demo](media/Demo_1.gif)

**Graphbasierte Beziehungen**  
Dieses GIF zeigt, wie zu einem ausgewählten Element logisch benachbarte Elemente hervorgehoben werden (über eine vereinfacht Kollisionsprüfung)

![Graph Demo](media/Demo_2.gif)

---

## Funktionen
- **Natürliche Sprache → 3D-Selektion**  
  Textbasierte Anfragen wie *„Zeige alle Stützen mit Höhe > 3 m“* führen direkt zu einer visuellen Auswahl im Modell
- **IFCProperty und Quantity-Abfragen**  
  Nutzerbegriffe werden automatisch auf passende IFC-Properties und Quantities abgebildet
- **Interaktiver 3D-Viewer**  
  Elemente können hervorgehoben, isoliert oder fokussiert werden
- **Semantische Suche**  
  Auch unscharfe oder ungenaue Anfragen werden über Embeddings interpretiert
- **Graphbasierte Modelllogik**  
  Beziehungen zwischen Bauteilen, Typen und Kontexten werden intern als Graph modelliert
- **Chatbasierte Bedienung**  
  Der Viewer wird direkt über Sprache gesteuert, ohne manuelle Filterlogik

---

## Technischer Ablauf

1. **Frontend**
   - React-basierter IFC-Viewer (xeokit)
   - Chat-Interface zur Texteingabe
2. **Backend**
   - API verarbeitet Nutzeranfragen
   - Übersetzung von natürlicher Sprache in strukturierte Modellabfragen
3. **Datenebene**
   - IFC-Modelldaten
   - Vektorbasierte Suche (Embeddings)
   - Graphdatenbank zur Abbildung von Beziehungen
4. **Ergebnis**
   - Rückgabe als Viewer-Aktionen (Selektion, Isolation, Fokus)

---

## Beispiel-Anfragen
Diese Anfragen sind im Demo zu sehen:

- „Zeige alle Wände mit Höhe > 4 m“
- „Isoliere alle Wände mit Höhe > 4 m“
- „Zeige alles“
- „Auswahl löschen“

---

## Hinweise
- Ausschließlich Demo- und Testmaterial
- Nutzung von xeokit erfolgt nur im Rahmen einer nicht-kommerziellen Lern- und Demoumgebung

---

## Kontakt
**Vahdet** | Bauingenieur (M. Sc.)

Feedback oder Austausch gerne über [LinkedIn – Profil](https://www.linkedin.com/in/vahdet-çakır-035005341)