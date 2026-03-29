---
"@llamaindex/liteparse": minor
---

Add text line coordinate tracking and legal line number detection. When `textLineTracking` is enabled, each parsed page includes a `textLines` array where every entry carries the reconstructed line text, its union PDF bounding box, an optional detected printed line number, and a `sourceItems` array with the individual text items that were combined to form the line (each with its own bounding box). Also adds `searchTextLines()` utility for finding text across lines and retrieving their bounding boxes.
