RBI Grade B — Management Study App (Offline PWA)

INSTALL ON ANDROID (nothing leaves your phone)
1. Install Termux (from F-Droid or GitHub releases).
2. In Termux:
     pkg install python
     termux-setup-storage
3. Unzip RBI_Grade_B_Management_PWA.zip somewhere on the phone, then in Termux:
     cd ~/storage/shared/Download/rbi_mgmt_pwa   (adjust to your folder path)
     python -m http.server 8080
4. In Chrome open  http://localhost:8080  -> wait for "Ready to use offline"
   -> menu (three dots) -> "Install app" (or tap the Install button in the menu).
5. Done. You can close Termux; the installed app works 100% offline.
   Always use port 8080 — your progress, highlights, notes, and flashcard mastery are saved per address.

FEATURES
1. Study Material:
   - Organized directly by the RBI Grade B Management syllabus (Part 1 & Part 2).
   - Expandable side menu with individual color-coded topic progress bars + overall progress bar.
   - Displays exact verbatim mapped textbook chapters/pages (RM, ROB, HRM, VEL, CM, FER) in reflowable EPUB layout.
   - Font size (A− / A+), line spacing (↕), Dark/Light theme (◐), full-text search, bookmarks (☆), and Mark Learned (✓).
2. Notes:
   - Select any text in Study Material -> tap "✎ Highlight".
   - All highlights are grouped by syllabus topic in the Notes tab with Jump to Text, Copy, Remove, and Export (.md).
3. Flashcards:
   - Practice active-recall flashcards for your Learned Topics (or switch to All Topics / Needs Review).
