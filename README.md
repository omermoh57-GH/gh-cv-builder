# GH CV Builder v3.0

Arabic/English static CV editor for Golden Horizon Company for Recruitment. Open the published site or index.html.

- A4 profile with enlarged full-length photo, portrait, larger text and embedded flags for listed nationalities (flag PNGs rendered from Noto Color Emoji, SIL OFL 1.1). No external runtime dependencies.
- Agency references: CODE-YYMMDD-NNN (daily sequence). Only non-personal sequence counters are stored locally in the current browser; cross-device uniqueness is not guaranteed.
- Candidate data and photos are processed in memory and never uploaded or persisted by the app. Close or refresh to clear. Never commit candidate data or passport images.
- Client PDF excludes the external agency name, passport metadata and image, birth date and place. Religion is optional and visible in the client copy only when the candidate's consent checkbox is checked. Marital status and children are independent optional fields. Admin PDF includes internal details and requires a passport image, rendered uncropped on the last A4 page. No height or weight fields.
- Employment periods add automatically; verify overlapping periods. Extra employment rows paginate to additional A4 pages.
- Fixed labels and choices are bilingual; free text is not translated. Browser printing: choose Save as PDF, A4, disable headers/footers, retain background graphics.
- Central SharePoint registration and global sequence coordination are future integrations.
