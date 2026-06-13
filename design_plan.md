# TechTalk Summit - Design Document

## 1. Overview
A single-page, responsive website for a 1-day technical conference featuring 6 one-hour talks, a lunch break, and category-based filtering.

## 2. Technical Stack
- **Frontend:** HTML5, Vanilla CSS (Modern Flexbox/Grid), Vanilla JavaScript (ES6+).
- **Backend:** Node.js (Express) to serve the application.
- **Data:** Embedded JSON object within the HTML for "serverless" portability and fast search performance.

## 3. Application Structure
- `server.js`: Node.js/Express server.
- `public/index.html`: The single-page application containing all CSS and JS.

## 4. Visual Design & Aesthetic
- **Theme:** Modern Dark/Professional theme (Slate/Indigo color palette).
- **Typography:** Sans-serif (Inter or system fonts).
- **Layout:**
    - **Header:** Sticky navigation with event title and search bar.
    - **Search Section:** Dynamic input field to filter by categories (keywords).
    - **Schedule Timeline:** A vertical timeline layout where each talk is a "card".
    - **Talk Cards:** Highlighting title, speakers, categories (as tags), and description.
    - **Lunch Break:** A visually distinct "Relax" card in the timeline.

## 5. Schedule Logic (Starting 10:00 AM)
1. **Talk 1:** 10:00 - 11:00
2. *Transition (10m)*
3. **Talk 2:** 11:10 - 12:10
4. *Transition (10m)*
5. **Talk 3:** 12:20 - 13:20
6. **Lunch Break:** 13:20 - 14:20 (1 hour)
7. **Talk 4:** 14:20 - 15:20
8. *Transition (10m)*
9. **Talk 5:** 15:30 - 16:30
10. *Transition (10m)*
11. **Talk 6:** 16:40 - 17:40

## 6. Features
- **Real-time Search:** Filtering talks by category tags as the user types.
- **Interactive UI:** Smooth transitions when filtering; hover effects on talk cards.
- **Responsive:** Mobile-friendly timeline layout.

## 7. Next Steps
- Generate realistic technical talk data.
- Implement the HTML/CSS/JS architecture.
- Create the Node.js server.
