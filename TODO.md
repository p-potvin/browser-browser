# TODO

## Scene markers on library videos (noted Thu, 17 Dec 2026 — project broken, not done yet)

Every app that plays a video from the library now lets the operator place **scene markers** (labelled frames, used as
training data) in the file's sidecar. browser-browser should get the same bar wherever it plays a local library video,
once the project works again.

- **Contract:** the sidecar's root `markers` list. Canonical code: vault-raggae `app/markers.py` (also vendored into
  vision-lab), vault-explorer `src/scene-markers.js`. Fields: `id, seconds, frame, fps, end, label, title, tags,
  source, created, updated`; `frame = floor(seconds * fps)`, `seconds` = the frame's start; list sorted by `seconds`;
  re-read the sidecar before each write and keep other apps' markers and unknown keys.
- **Labels:** newest `G:\TubeLab\vocab\vocab-<n>.json` + `G:\TubeLab\vocab\custom-labels.json` (labels created from the
  bar). Or call the gateway: `GET/POST /v1/markers/labels`, `GET/POST /v1/markers/{vw_id}`,
  `POST /v1/markers/{vw_id}/{marker}/edit|delete` (writes loopback only).
- **UI (same layout as the others, browser-browser's own CSS tokens):** time field (`1:23.456`, `83.4`, `f2500`),
  frame readout `f N @ fps`, label field with suggestions and a "Create label" row; `M` focus, `Enter` add (empty =
  previous label), `Alt+←/→` one frame, `Alt+Shift+←/→` one second, `Ctrl+Z` undo; ticks on a timeline.
- Reference UIs: vault-explorer `js/player/scene-markers.js`, the catalog app
  `rust/raggae-catalog/ui/src/components/MarkerBar.tsx`, TubeLab `src/tubevision/lab.html` (`markerBar`).
