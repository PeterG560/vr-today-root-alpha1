vr-today-root3
==============

Scope:
- This build attaches ONLY the requested “Today” menu titles to the base frame (layout-base-1i).
- It preserves a neutral 17×12 grid frame with consistent borders to avoid regressions.
- No AI images; no logo changes. Assets folder included but empty by design.

Row 12 menu titles (cell groups):
- B12–E12 : HELP
- F12–H12 : Enquiries
- I12–K12 : Reports
- L12–N12 : Setup
- O12–Q12 : Log Out

Type specs for Row 12 buttons (per prior conventions):
- Font family: Calibri (fallback: Arial, system-ui)
- Weight: Bold
- Size: 11px (button labels)
- Text color: #000
- Alignment: centered (both axes)
- Border: double (simulated by 2px solid inner + 1px outline)

Notes:
- The rest of the grid tiles are placeholders (no shading or weekend colors applied here),
  because the request is strictly a title patch to be treated as a baseline for “Today”.
- If you need the weekend shading, DD/MM/YY styles, or status-square colors re-applied,
  say the word and I’ll issue vr-today-root3a with those visuals re-enabled.

Files:
- index.html  -> 17×12 grid and Row 12 titles
- styles.css  -> minimal styles for grid and buttons
- assets/     -> empty (placeholder, no images)
