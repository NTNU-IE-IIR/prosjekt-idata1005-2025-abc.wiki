# Wireframe‑Only User‑Testing Summary  
_Comparing Iteration 1 (Kanban board) vs. Final Wireframe (List view)_

|                         |                                       |
|-------------------------|---------------------------------------|
| **Test Session Date**   | 15 February 2025 |
| **Participants**        | 1 power‑users (parent who run their household chores weekly) |
| **Scope**               | First‑pass clickable wireframe, not yet functional |

---

## 1 Objectives
1. Validate whether users can **find a specific task** and understand its status/owner at a glance.  
2. Collect **preferences for layout** (Kanban vs. List) before committing to high‑fidelity UI.  
3. Identify missing controls or data points important for day‑to‑day use.

---

## 2 Method
- **Prototype A (Iteration 1)** – three‑column Kanban board (New, Ongoing, Completed).  
- **Prototype B (quick sketch)** – sortable table/list.  
- Think‑aloud walkthrough + “five‑second test” for first‑impression clarity.  
- Notes captured in FigJam; no metrics, purely qualitative.

---

## 3 Key Tester Wishes & Pain Points (from Prototype A)

| ID | Feedback / Wish | Impact on Final Wireframe |
|----|-----------------|---------------------------|
| W1 | “I can’t tell who owns the red card; I have to click each card.” | **Add visible Owner column** in list. |
| W2 | “Cards are pretty, but I’d rather sort by priority.” | **Switch to sortable list** with Priority badges. |
| W3 | “New column makes sense, but dragging is overkill; I usually just mark Done.” | **Replace drag‑to‑Done with one‑click status dropdown**. |
| W4 | “Need to search by description; scrolling a long board is tiring.” | **Add global search bar** above list. |
| W5 | “How many tasks are done? In the board I only see colours.” | **Show numeric status counts** in list header and on auto‑distribute button. |

---

## 4 How the Final Wireframe Reflects Their Input

| Area            | Iteration 1 (Kanban)                         | Final Wireframe (List)                               |
|-----------------|----------------------------------------------|------------------------------------------------------|
| **Layout**      | Three draggable columns                      | Single table with sortable headers                   |
| **Status**      | Column placement & card colour               | Badge in each row; “Status” column sortable          |
| **Owner info**  | Hidden inside each card                      | Always visible “Owner” column                        |
| **Search**      | None                                         | Search‑by‑description field (top‑left)               |
| **Bulk actions**| Drag cards individually                      | Toolbar buttons: **Auto distribute tasks**, **Close all done** |
| **People panel**| Slim “People in project” sidebar (2 names)   | Expanded “People in household” sidebar (Add/Edit/Delete) |
| **Priority**    | Colour of card background                    | Explicit **Priority** column with legend colours     |

---

## 5 Takeaways
* **List trumps board** for users who manage 10–20 chores at once; scanning & sorting outweighs drag‑and‑drop.  
* **Persistent data columns** (Owner, Priority) prevent “mystery cards.”  
* **Global search + numeric feedback** builds confidence that nothing is lost off‑screen.  
* Participants were comfortable losing Kanban “visual progress” once they gained quick status toggles and counts.

---

## 6 Next Steps
1. Build hi‑fi mock with the list layout exactly as in the final wireframe.  
2. Add inline editing interactions (status dropdown, priority selector).  
3. Re‑test with the same two users + one additional household to confirm list view scales.

---

*Prepared by:* UX Lead (Thomas Bolli) | 15 February 2025
