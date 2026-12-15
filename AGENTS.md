# 365 – Un anno per te: project boundaries
- This is the only active development repository, `365-un-anno-per-te/365-un-anno-per-te.github.io`. The canonical site is `https://365-un-anno-per-te.github.io/` (root directory of its own dedicated origin). The previous `robepi3/365-un-anno-per-te` repository is migration-only; never develop features there.
- Do not use ROBE FIT code, visuals, links, app identifiers, or storage. Never modify `robepi3/robefit` while working on a 365-only request.
- Preserve the manifest identity/start URL and the localStorage keys `365-un-anno-per-te-v1`, its mirror and badge preference unless the owner explicitly approves a data migration with backup.
- Service worker requests must be limited to this app’s own origin and directory; cache operations must use its own `365-cache-` namespace. Never clear all origin caches or storage.
- Preserve the approved 365 icon in the favicon, Apple touch icon and manifest; do not copy ROBE FIT assets.
- Keep deployment and commits within this repository. A different hostname requires a planned backup/restore and explicit owner approval.
