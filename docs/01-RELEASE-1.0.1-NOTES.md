# IRGEZTNE Workspace — Release 1.0.1 Notes & Workshop Architecture Baseline

## Key Improvements in 1.0.1
- **Web Studio Publishing:** Added GitHub Pages one-click publishing alongside Cloudflare Pages, Netlify, Hosting (SFTP/FTPS), and Local ZIP export.
- **Unified Template Media Adapter:** Built-in template images (`assets/template-media/`) are served into Editor Workbench via lightweight `blob:` URLs (`editorWorkbenchMediaAssetsV084H`) and persisted/exported as clean relative `assets/` paths without bloating local storage or duplicating binary blobs.
- **Workshop Readiness:** This single-source asset boundary prevents storage bloat when external Workshop templates, themes, and components are installed in future versions.
- **Window & UI Responsiveness:** Disabled background throttling for minimized windows, removed global DOM mutation observers, compacted the Office workspace chrome, and fixed Calendar header typography in the Information panel.
