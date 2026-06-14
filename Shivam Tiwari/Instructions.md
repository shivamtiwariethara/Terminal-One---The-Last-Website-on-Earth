# Terminal One - The Last Website on Earth

**Category:** Web Development


## Context

Terminal One Interactive is building a browser based mystery game in which the entire game world exists inside a single website. Players explore hidden sections, decode encrypted messages, and solve password protected challenges to uncover the story of a global network collapse. This milestone delivers the playable web application as a deployable build for desktop and mobile browsers.

This milestone covers the core puzzle website, the progress and achievement system, the leaderboard, and an administration panel for managing puzzle content. It does not cover native mobile applications, payment systems, or multiplayer features.


## Project Information

| Field | Details |
|---|---|
| Category | Web Development |
| Project Type | Browser based ARG puzzle game |
| Client / Brand | Terminal One Interactive |
| Platform / Medium | Responsive web application, desktop and mobile browsers |
| Deliverable Type | Source code (.zip), documentation (.md), database scripts (.sql) |
| Primary Goal | Build a multi stage puzzle website with hidden pages, password challenges, progress tracking, leaderboard, and an admin panel |


## Main Goal

Build a working browser based puzzle game where the website itself is the game world. You must implement a sequence of interconnected puzzle stages, each unlocked by solving the previous stage, alongside supporting systems for player progress, achievements, and content administration.

1. A public facing puzzle website with exactly 5 sequential puzzle stages
2. A player progress and achievement tracking system
3. A leaderboard displaying player completion times
4. An administration panel for creating and editing puzzle stages and clues


## About Terminal One Interactive

Terminal One Interactive is a digital entertainment studio that builds browser based games, alternate reality experiences, and interactive storytelling platforms. The studio has an existing visual identity (logo and color palette provided in reference assets) but no existing puzzle game codebase. This project is the first playable build of the Terminal One concept.

**Brand tone:** Minimal, technical, retro terminal aesthetic
**Brand line / tagline:** `The signal still answers.`


## Requirements

You will build a responsive puzzle website with sequential stages, an encoded clue system, progress tracking, a leaderboard, and an admin panel for content management.

### Core Gameplay / Functionality

1. The website presents a landing page styled as a retrieved terminal interface with a single entry prompt.
2. The game contains 5 sequential puzzle stages, each accessible only after the previous stage is marked complete.
3. Each puzzle stage contains one encoded message that the player must decode to obtain a password.
4. Each puzzle stage contains one password input field that unlocks the next stage when the correct password is entered.
5. Incorrect password submissions display an error message and do not unlock the next stage.
6. Each puzzle stage displays at least one clue asset (image, text file, or audio file) relevant to that stage's puzzle.
7. The final stage, once completed, displays an ending screen summarizing the in game narrative conclusion.

### Encoding and Clue System

- At least 2 stages use a Caesar cipher or ROT13 encoded text clue.
- At least 1 stage uses a Base64 encoded string embedded in the page source or an asset file.
- At least 1 stage uses a hidden element in the page HTML (revealed via browser inspection) containing part of the password.
- At least 1 stage uses an image asset with text embedded in the image itself (the player must view the image to read the clue).
- Each encoded clue has exactly one corresponding password value stored in the database.

### Progress Tracking and Achievements

- Player progress is stored per session using a unique player identifier generated on first visit.
- The system records the timestamp when each stage is unlocked and when each stage is completed.
- The system awards an achievement badge when a player completes all 5 stages.
- The system awards an achievement badge when a player completes any stage in under 2 minutes.
- A player facing progress page displays which stages are complete, in progress, or locked.
- A player facing achievements page displays earned and unearned achievement badges.

### Leaderboard

- The leaderboard displays the top 10 players ranked by total completion time, from fastest to slowest.
- The leaderboard displays player display name, total completion time, and completion date.
- The leaderboard updates automatically when a player completes stage 5.
- Players can set a display name before their result appears on the leaderboard.

### Administration Panel

- The admin panel is accessible only after entering a single shared admin password.
- The admin panel displays a list of all 5 puzzle stages with their title, order number, and password value.
- The admin can edit the title, clue text, and password value for each stage through a form.
- The admin panel does not require a database migration tool or user account system beyond the single shared password.

> **Rule for this section:** Every requirement above is testable by direct interaction with the running application or by inspecting the database and source files.


## Visual & Technical Specs

### Dimensions / Sizing

- **Canvas / Layout:** Responsive layout, minimum supported width `320px`, maximum content width `1200px`
- **Resolution:** Target rendering at standard desktop resolution `1920 x 1080` and mobile width `375px`
- **Color mode:** sRGB

### Typography

| Usage | Font | Notes |
|---|---|---|
| Headings | Share Tech Mono | All terminal headings and stage titles |
| Body | IBM Plex Mono | All body text, clue text, and form labels |
| Monospace data | JetBrains Mono | Code blocks, encoded strings, password input fields |

**Not allowed:** Script fonts, decorative fonts, serif fonts, default system sans-serif fonts as primary typefaces.

### Colors

| Purpose | Color name | Hex |
|---|---|---|
| Primary | Terminal Green | `#39FF88` |
| Accent | Signal Amber | `#FFB347` |
| Background | Void Black | `#0A0E14` |
| Text | Phosphor White | `#E6F1EC` |

**Color rules:**
1. No gradients, glow effects, or drop shadows on text or buttons.
2. All interactive elements (buttons, inputs, links) use Terminal Green or Signal Amber from the palette above.
3. Error states use a single additional color, `#FF4F4F`, for error text only.


## Technical Requirements

- **Frontend Framework:** React 18 with Vite
- **Backend Framework:** Node.js with Express
- **Database:** SQLite
- **Authentication:** Single shared admin password stored as an environment variable, no user account system for players
- **Hosting:** Self contained build runnable via `npm run dev` and `npm run build`
- **Language:** JavaScript (ES6+), HTML, CSS
- **Browser support:** Chrome, Firefox, Edge, Safari, latest 2 versions
- **Code quality:** Functions and components are named according to their purpose, code is organized by feature folder, no unused files in the final build.

### Allowed Tech Stack
1. React 18 + Vite (frontend)
2. Express + SQLite (backend and data storage)
3. CSS Modules or plain CSS (styling)

### Not Allowed
- Paid plugins or premium UI kits
- Third party authentication providers
- Cloud database services (must use local SQLite file)
- Real time multiplayer or WebSocket based features


## Design Direction

**Do:**
- Use a dark terminal style background across all pages
- Use monospace typography for all text
- Use simple geometric icons for navigation and achievement badges

**Do not:**
- Use stock photography or lifestyle imagery
- Use rounded, playful, or cartoon style UI elements
- Use any licensed characters, logos, or trademarks


## Reference Materials

| Asset | File / Location |
|---|---|
| Brand color palette and logo mark | `assets/reference/terminal_one_brand.png` |
| Stage clue image example (embedded text clue) | `assets/reference/stage_clue_example.png` |
| Encoded message example (Base64 sample) | `assets/reference/encoded_sample.txt` |
| Admin panel layout reference | `assets/reference/admin_panel_reference.png` |

**How to use these references:** Match the color palette and overall terminal aesthetic shown in the brand reference. The clue image example demonstrates the expected format for image based embedded text clues; replicate this style for the stage requiring an image based clue. The admin panel reference shows the expected table and form layout; exact spacing may be adjusted for responsiveness.


## Deliverables

| Sno. | Item | Format | Notes |
|---|---|---|---|
| 1 | Source code repository | `.zip` | Complete frontend, backend, and database setup scripts |
| 2 | Puzzle stage content (5 stages) | Embedded in database seed file | Includes clue text, encoded messages, and passwords |
| 3 | Progress and achievement system | Source code module | Player progress page and achievements page |
| 4 | Leaderboard module | Source code module | Top 10 leaderboard with display name and completion time |
| 5 | Administration panel | Source code module | Password protected stage editor |
| 6 | Database schema and seed script | `.sql` | Creates and populates all required tables |
| 7 | README documentation | `.md` | Setup, build, and run instructions |
| 8 | Clue asset files | `.png` / `.txt` / `.mp3` | All clue assets referenced by the 5 puzzle stages |

### File Naming Convention

All delivered files follow this exact pattern:

```
terminal-one_[item-name]_[version]_[YYYY-MM-DD].[ext]
```

**Example:** `terminal-one_source-code_v1_2026-06-14.zip`

Rules:
- Use lowercase kebab-case for all file names
- No spaces
- No alternate naming structures

### Folder Structure

```
terminal-one/
  client/
    src/
      pages/
      components/
      assets/
  server/
    routes/
    db/
    seed/
  docs/
    README.md
```


## Scope Boundaries

### DO
- Build all 5 puzzle stages with working encoded clues and password validation
- Implement progress tracking, achievements, leaderboard, and admin panel as described
- Use free or self made placeholder clue assets where needed

### DO NOT
- Build native mobile applications
- Implement real time multiplayer or chat features
- Implement payment, donation, or subscription systems
- Implement third party social login


## Tool Requirements

- **Required tools:** Node.js 18+, npm, SQLite
- **Acceptable alternatives:** Yarn in place of npm
- **Forbidden:** Paid hosting services, paid plugins, AI generated placeholder text left unedited in final clue content


## Quality Control / Pre-Submission Checklist

1. [ ] All 5 puzzle stages are reachable in sequential order through the application
2. [ ] All 5 encoded clues produce a password that matches the database value for that stage
3. [ ] The leaderboard displays the top 10 completion times in correct order
4. [ ] The admin panel requires the admin password before displaying stage data
5. [ ] All files follow the required naming convention
6. [ ] The application runs with `npm run dev` without console errors
7. [ ] The database seed script creates all required tables and sample data


## Acceptance Checklist

1. [ ] The landing page displays the terminal entry prompt
2. [ ] Stage 2 is inaccessible until stage 1's password is submitted correctly
3. [ ] At least 2 stages use Caesar cipher or ROT13 encoded text clues
4. [ ] At least 1 stage uses a Base64 encoded clue
5. [ ] At least 1 stage uses a hidden HTML element clue
6. [ ] At least 1 stage uses an image based embedded text clue
7. [ ] The achievements page displays the all stages complete badge after stage 5 is finished
8. [ ] The leaderboard updates after a player completes stage 5
9. [ ] The admin panel allows editing of stage title, clue text, and password value


## Evaluation Criteria

- All 5 stages are present and sequentially gated by password validation
- Each required encoding type (Caesar/ROT13, Base64, hidden HTML, embedded image text) appears at least once across the 5 stages
- Progress, achievements, and leaderboard data persist in the SQLite database
- The admin panel password gate functions and the stage editor saves changes to the database
- Code is organized according to the folder structure above with no unused files


## Designer's / Developer's Choices

| Decision | Accepted Options |
|---|---|
| Narrative theme for each puzzle stage | Any theme consistent with a network collapse mystery |
| Specific clue asset content (images, audio) | You may create original placeholder assets |
| Achievement badge icon style | Any simple geometric icon style consistent with the design direction |


## Delivery Terms

- **Revisions included:** 2 rounds of minor revisions
- **Allowed revision types:** Text changes to clue content, color adjustments within the approved palette, layout spacing changes
- **What does not count as a revision:** Adding new puzzle stages, changing the tech stack, adding new feature systems
- **Delivery method:** ZIP file under 1.5 GB containing source code, documentation, and seed data


## Final Goal

You deliver a working browser based puzzle game where a player can progress through 5 sequential stages by decoding clues and entering passwords, track their progress and achievements, see their result on a leaderboard, and where an administrator can manage all puzzle content and view player records through a password protected admin panel.