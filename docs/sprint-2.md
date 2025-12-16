# Sprint 2 — Image Processing & B-Spline System (3–4 weeks) 🎯

**Goal:** Implement robust image upload and preprocessing, edge detection/contour extraction, and B-spline fitting + an interactive editing preview.  
**Duration:** 3–4 weeks

## Objectives
- Image upload and preprocessing pipeline
- Edge detection, contour extraction, simplification
- B-spline fitting algorithm and export formats
- Interactive B-spline editor prototype (canvas/SVG)
- Unit tests for main algorithms

## Key Tasks
- [ ] Implement `/upload` endpoint with file validation and storage (max size limit)
- [ ] Implement image preprocessing (resize, grayscale, contrast)
- [ ] Integrate edge detection (Canny/Sobel) and contour extraction (OpenCV or JS alternative)
- [ ] Implement path simplification (Ramer–Douglas–Peucker)
- [ ] Implement B-spline fitting (SciPy or JS implementation) and JSON export format
- [ ] Add editor UI for control point manipulation (zoom/pan, add/remove points)
- [ ] Add preview export options: `.spline.json`, `.gcode`, and simple SVG output
- [ ] Add unit tests and example input images

## Acceptance Criteria
- Upload → Analyze → Preview round-trip works locally
- Produced `.spline.json` matches schema in `planning/plan.md`
- Editor allows basic manipulations and exports
- Tests cover edge detection and path simplification utilities

## Deliverables
- `/analyze` and `/spline/fit` endpoints implemented
- B-spline exporter and example files under `examples/`
- Demo screenshots and a brief usage guide in docs

## Blockers / Risks
- Choosing between Python (OpenCV/SciPy) and JS implementations — evaluate tradeoffs early
- Performance concerns for very large images — add sizing guidelines

---
*Tip:* Provide a few canonical example images that exercise simple, medium, and complex cases for regression testing. 🧪
