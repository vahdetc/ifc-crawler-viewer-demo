[Deutsch](README.de.md)

# IFC AI Viewer – Demo

> Demo of an IFC viewer combining natural language input with direct 3D interaction

---

## Demo

**Chat → Viewer interaction**  
This GIF shows how elements can be filtered and directly selected / isolated in the 3D viewer via the chat

![Chat Demo](media/Demo_1.gif)

**Graph-based relationships**  
This GIF shows how logically related neighboring elements are highlighted for a selected element  
(based on a simplified collision check)

![Graph Demo](media/Demo_2.gif)

---

## Features
- **Natural language → 3D selection**  
  Text-based queries such as *“Show all columns with height > 3 m”* result in a direct visual selection in the model
- **IFC property and quantity queries**  
  User input is automatically mapped to relevant IFC properties and quantities
- **Interactive 3D viewer**  
  Elements can be highlighted, isolated, or focused
- **Semantic search**  
  Fuzzy or imprecise queries are interpreted using embeddings
- **Graph-based model logic**  
  Relationships between elements, types, and context are internally represented as a graph
- **Chat-based interaction**  
  The viewer is controlled directly via language input, without manual filter logic

---

## Technical flow

1. **Frontend**
   - React-based IFC viewer (xeokit)
   - Chat interface for text input
2. **Backend**
   - API processes user queries
   - Translation of natural language into structured model queries
3. **Data layer**
   - IFC model data
   - Vector-based search (embeddings)
   - Graph database for relationship modeling
4. **Result**
   - Returned as viewer actions (selection, isolation, focus)

---

## Example queries
The following queries are shown in the demo:

- "Show all walls with height > 4 m"
- "Isolate all walls with height > 4 m"
- "Show everything"
- "Clear selection"

---

## Notes
- Demo and test data only
- xeokit is used exclusively for non-commercial learning and demonstration purposes

---

## Contact
**Vahdet** | Civil Engineer (M. Sc.)

Feedback or questions via [LinkedIn – Profile](https://www.linkedin.com/in/vahdet-çakır-035005341)
