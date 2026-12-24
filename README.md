# Jai Kankariya — Engineering Portfolio — Final

Final website package with approved Resume V7.1. Eleven pages, ten projects. Intended public address: https://jaikankariya.github.io/.

## Preview
Extract the ZIP. On Windows, double-click `Start_Preview.bat` (requires Python and free port 8000), or open a terminal in the folder and run `python -m http.server 8000 --bind 127.0.0.1`. Open http://127.0.0.1:8000/. Close the server window when finished. External YouTube video needs internet. The robotic arm viewer supports WebGL or a canvas fallback; a pick-and-place video is available without WebGL. The mobile home layout includes a compact headshot.

## What's new
The six-axis arm page includes the Fusion screenshot, 17-page design report with a Claude assistance acknowledgment, pick-and-place video, interactive kinematic demo, FEA and optimization figures, and exploded view. All standalone engineering drawing PDFs and source CAD files (F3D, STEP, STL, and Fusion generator) have been removed from the site. Three key engineering drawings are included in the report; the remaining standalone drawings are not hosted. The CAD practice collection uses normalized visualization meshes rather than original STL files. Interactive viewers still send display geometry to browsers, which visitors may be able to extract; do not treat them as a method of protecting confidential designs. Images and PDF pages can also be saved. No study guide or other private prep materials are included. The revised computations and tolerances have not been independently validated by this website build.

## Before publishing
- Resume V7.1 is included at `assets/resume.pdf`. This approved PDF includes a phone number, which will be publicly visible if uploaded.
- Review research and MEDesign preview sharing permissions; raw research and MEDesign CAD files remain excluded. Images may still be saved by visitors.
- Confirm permission to disclose Vetology results.
- Review and reproduce the robotic-arm computations before claiming individual proficiency; no physical validation has been performed.
- The FIRST simulator is illustrative, not telemetry.
- Deployment: upload the extracted contents to the root of `main` in `jaikankariya/jaikankariya.github.io` and enable GitHub Pages (Deploy from a branch, main, / (root)).
