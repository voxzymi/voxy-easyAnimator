# Panel technology: why a CEP HTML panel, and how to move to UXP

## What was checked

- **Searched** for Adobe's current recommendation for After Effects panels. Results (secondary sources; Adobe's own blog host
  was not reachable from the build environment, so the primary page could **not** be read):
  - CEP (HTML panels) still works in After Effects today.
  - Adobe has announced a move to **UXP** and a multi-year phase-out of CEP. One source quotes an After Effects UXP **public
    beta for November 2026**; another says CEP is disabled by default in December 2028 and removed later. An April 2026 note
    says there is no production UXP panel framework for After Effects yet.
  - The After Effects SDK guide describes native AEGP panels (the "Panelator" sample) as far more work than an HTML5 panel
    and recommends the HTML5 panel route.
- **Please verify** the roadmap on Adobe's developer site; dates differ between sources.

### Update for After Effects 2027 (checked 2026-12-14)

The project now targets After Effects 2027 (version 27.0, released November 2026). Two web searches (search summaries only;
the Adobe pages themselves were not reachable from this environment, so none of this was read at the source) report:

- A UXP **public beta** for After Effects is open. One Adobe post says UXP plugins can be built and tested against
  After Effects **27.1 and later** with UXP Developer Tool 2.4. Adobe's migration page lists UXP general availability (with
  hybrid plug-ins) for **Q2 2027**.
- **CEP:** marketplace cut-off and default-disabling are scheduled for **December 2028** (users can switch it back on);
  one source says removal from December 2029. I found no source saying CEP is removed in 2027.
- An After Effects **27.0 SDK** has been published, with a note to recompile plug-ins. Its contents (compiler, platform
  changes, PiPL or folder changes) were **not** read.
- One bug report says new CEP extensions failed to load in After Effects 26.3. That is a different problem from removal,
  but it is a reason to test the panel on a real 2027 install first (checklist items B1 to B3).

**What this means for the choice:** CEP is still the supported way to ship a panel for 2027 and is the only one that is not
beta, so it stays. The UXP adapter swap described below is the migration path once UXP is general availability.

## Decision

A **CEP HTML panel**, because it is what works and is supported today, with all behaviour in plain JavaScript modules that know nothing
about CEP:

```
ae_host/panel/js/core/*   state, eyes, settings, controller (tested in Node, 79 tests)
ae_host/panel/js/api/*    HTTP clients for the service and the host bridge
ae_host/panel/js/ui/*     DOM drawing
ae_host/panel/js/adapters/cep.js   the ONLY file that knows about CEP (or a plain browser)
```

Moving to UXP means writing `adapters/uxp.js` (file access, open URL, window calls) and a `manifest.json`; the controller, clients and
view are reused. The panel never calls ExtendScript: every project change goes through the C++ plug-in's localhost bridge.

## Full screen

A docked CEP panel cannot grow past its dock and cannot overlay the screen. Approach used (as the task allows):

- Two CEP extensions in one bundle: the dockable **Voxy EasyAnimator** panel and a floating (Modeless) **Voxy EasyAnimator (Full
  screen)** window sized to the monitor (`resizeContent(screen.availWidth, screen.availHeight)`).
- The **Full screen** button opens the floating window and closes the docked panel; **Normal size** does the reverse.
- The work moves with the user: the Make Layers job ids, hair sections and eye states are saved (`settings.session`), and the
  service keeps the job files, so the new window restores them.

**Limits:** it is a floating window, not a true overlay; the window's position is chosen by After Effects/the OS (CEP cannot move it);
the OS maximize button works on the floating window. Not verified inside After Effects (checklist items B7 to B9).
