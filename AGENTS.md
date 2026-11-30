# Homework design standard

User instruction, 14 November 2026: for any future homework creation or edit at any level, use **A2.1 – H1 3–4. Ders** as the design and interaction reference:
https://ispanyolcacim.github.io/a2.1-tareas-ida/3-4.html

This applies to homework (ödev); do not confuse homework with classroom activities (ders içi etkinlik).

- Preserve each level's palette: A1.1 yellow, A1.2 purple, A2.1 vivid rose pink, A2.2 peach/coral, B1.1 cornflower blue.
- Follow the reference's compact centered cards, Nunito typography, rounded buttons, spacing, name dropdowns and responsive layout.
- Show student and correct/incorrect counts above the questions. Place **✔ Ödevi Teslim Et** in a separate bar above the progress indicator and question card.
- Present one question at a time. Place **← Geri**, the question counter and **İleri →** below the question card. Keep answered questions and feedback when navigating.
- For multiple choice, selecting an answer immediately locks it, marks the correct option green and the selected wrong option red, and shows the correct answer and explanation. Written answers use **Kontrol et** before showing feedback; preserve their grading rules.
- Use a collapsed section/question list for direct navigation when needed; keep its status indicators and progress updated.
- The top submission button opens a separate name-confirmation screen. Actual submission happens only on its final **✔ Ödevi Teslim Et** button; then show results and submission status. Preserve the original assignment key, score scale, endpoint and student roster.
- Preserve question content, listening assets and existing student drafts unless a user explicitly requests changes. Keep full listening transcripts locked until the relevant recording's questions are checked, unless the user specifies otherwise.
- Verify the changed interactions and submission payload without sending test student submissions to production.
- Reference implementation of the adapted layout: https://ispanyolcacim.github.io/a1.1-tareas/a11-9-10-ida.html

## Media provider restriction

User instruction, 15 November 2026: never use Fal for future work. Do not invoke Fal tools, upload to Fal, start Fal generations, suggest Fal, or resume previously prepared Fal jobs. Continue with other available methods.

## Required homework panel in every classroom activity

User instruction, 15 November 2026: every new or updated classroom activity at every level must include its lesson homework. Always add the established homework panel with a visible entry near lesson navigation. Verify the level and lesson against the current student portal and actual homework files; include every existing part and any real writing, listening or video assignment. Include the next lesson's Quizlet preparation when listed in the portal. Never invent a missing task or copy another lesson's links. Before publication, verify the panel opens and closes and that its links point to the correct live assignments. Treat a missing homework panel as unfinished work.

## Classroom activity file names

User instruction, 15 November 2026: use `DD-DD-ders-ici-ispanyolcacim-LEVEL.html` for classroom activity entry files. Both lesson numbers use two digits: `01-02`, `03-04`, `07-08`, `09-10`, `11-12`, etc. Level suffixes are `a11`, `a12`, `a21`, `a22`, `b11` and must match the page's actual level. For example, A1.1 uses `09-10-ders-ici-ispanyolcacim-a11.html` and `11-12-ders-ici-ispanyolcacim-a11.html`.

- Keep each activity in its level's existing repository. The canonical HTML entry is at the repository root; preserve its relative asset URLs.
- Preserve previously published entry URLs as small redirects to the canonical file, carrying the query string and any legacy hash for initial section selection; the canonical activity then removes the hash from the address. Keep the full activity in the canonical file only.
- Retain existing localStorage keys, lesson content, embedded resources, homework links and student data when renaming. Update maintained indexes, documentation and edited backlinks to the canonical URL.
- A compatibility redirect is a routing file, not another activity page; do not duplicate the lesson UI in it.
- This naming rule applies to classroom activities, not homework filenames. Do not invent an activity for a lesson that has not been prepared.

## Clean classroom activity URLs

User instruction, 15 November 2026: share and display classroom URLs ending in `.html`, without section fragments such as `#dictation-1`, `#estructura`, `#futuro` or `#bolum-2`, at every level. Tabs, keyboard navigation and previous/next controls must update the activity directly without adding a fragment. Honor an incoming legacy fragment for the initial section, then remove it with `history.replaceState` while preserving the path, query string, existing history state, answers and storage keys. Never append a default section on load. Use clean canonical URLs in messages, indexes and maintained activity links.


## A1.1 classroom colors

User instruction, 15 November 2026: all A1.1 classroom notes use pure black (`#000000`) for the “ESPAÑOL CON PROFE HAZEL” brand and structural text previously shown in brown. Use the decorative palette of A1.1 11–12 homework part 1 (`a11-11-12-ida-1-kisim.html`, styled by `a11-theme.css`): the same yellow-to-off-white background glow, white cards with pale yellow frames (`#f0e4ae`), yellow accents (`#ffdb53`), soft fills (`#fff8de`) and selected/primary button gradients (`#ffdb53` to `#fff19a`, hover `#f5cc31` to `#ffe475`). Keep brand and control labels black. Do not restore mustard/brown control labels, borders or hover fills. Classroom entries share `a11-classroom-theme.css`; keep its link after their other styles. Preserve deliberate instructional colors, including green/red/green 3–2–1 phrases and the red spelling reminder. Homework assignment pages retain their own separate styling.

User preference, 15 November 2026: use one small, relevant emoji beside each classroom navigation label, as in the A1.2 example. Keep the text labels and mark decorative emoji spans `aria-hidden="true"`.

## Required design for every A1.1 classroom activity

Explicit user instruction, 15 November 2026: use the approved colors AND design of `11-12-ders-ici-ispanyolcacim-a11.html` for every future A1.1 classroom activity and every update to an existing A1.1 classroom activity. This is the default design, not a one-lesson variation. Reuse the shared `a11-classroom-theme.css` palette described above: homework-style yellow gradients, white cards with yellow frames, pure-black branding and control labels. Retain the small transparent PNG logo, numbered navigation with one relevant emoji per tab, responsive card layout, individual answer locks and visible lesson-homework panel. Adapt the number and content of sections to the lesson while keeping this visual system. Do not substitute another level's design or revive the older brown/mustard theme unless the user explicitly changes this preference.

## Required student and teacher portal registration

User instruction, 15 November 2026: every new classroom activity must be registered and verified in BOTH the student portal's lesson-note mapping and the encrypted teacher portal catalog. This applies at every level. Updating an existing activity at its current URL is reflected by both portals' existing links; adding a new lesson requires updating both indexes explicitly. Treat portal registration as part of completing the activity, and do not claim automatic discovery. Preserve the teacher password and encrypted catalog, merge the new lesson without removing other entries, and publish only the re-encrypted teacher panel. Verify the correct level, lesson and clean activity URL in both portals before reporting completion.

## A1.1 H6 split homework assignments

User instruction, 30 November 2026: A1.1 lessons 21–22 and 23–24 each use two independently submitted homework parts. Match the existing Sheets headers exactly: `H6 – 21-22.Ders (1. KISIM)`, `H6 – 21-22.Ders (2. KISIM)`, `H6 – 23-24.Ders (1. KISIM)`, and `H6 – 23-24.Ders (2. KISIM)`. In the classroom homework panel, student portal, and encrypted teacher catalog, link both existing part files separately. Preserve the original question bank and each part's actual question count and score scale; never send a combined score to either column. When preparing the 23–24 classroom activity, verify its existing two homework files before publication.

## Dictation submission policy

User instruction, 30 November 2026: For A1.1 dictation homework, students type the heard Spanish text inside the homework page; automatically calculate the score and submit it to the exact existing Google Sheets homework column. Do not send the dictation text or score by email, and do not add EmailJS or other email submission mechanisms to new dictations. For 25–26, preserve the two independent keys `H7 – 25-26.Ders` (50 questions, 2 points each) and `25-26 Dictado` (100-point automatic scoring). Do not post synthetic student results to the production sheet when testing. Treat punctuation and capitalization as non-scoring, preserve Spanish accents and ñ; report missing, extra and incorrect words.

## Teacher panel visual consistency (all levels)

User instruction, 30 November 2026: Every lesson in the teacher panel must be a single standard lesson card matching the existing 1+2, 3+4, 5+6 and 7+8 cards. Do not render separate homework buttons or homework wrappers under the teacher-panel lesson cards for any level. Homework links must remain in each classroom activity's homework dialog and in the student portal's homework tracker. Preserve the authenticated encrypted teacher catalog, all other lesson entries and the current student tracking system. For new entries use the standard lesson card renderer and verify the lesson URL in both portals.
