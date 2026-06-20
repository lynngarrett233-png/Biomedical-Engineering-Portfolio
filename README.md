Biomedical Engineering & CAD Design Portfolio

A single-page portfolio website for Lynn Garrett, Biomedical Engineer — built as a static HTML file with a technical drawing / engineering-drawing-sheet visual theme (ruler/sheet numbering, mono labels, crosshair accents).

File


biomedical-engineering-portfolio.html — the entire site (HTML, CSS, and JS in one file, no build step required)


How to view it

Just open the HTML file directly in any browser, or upload it to any static host (GitHub Pages, Netlify, Vercel, etc.).

Page structure

The site is laid out as seven numbered "sheets," with a fixed side ruler that highlights the current section as you scroll:

SheetSectionContents01IntroHero header, short bio, skill tags, CTA buttons02ToolsSoftware grid: SolidWorks, AutoCAD, FreeCAD, Autodesk Inventor, Fusion 360, QGIS, ArcGIS03WorkProfile card (name/LinkedIn/email) + the four featured projects04CapabilitiesSix capability cards, including a certifications card05ProcessFour-step workflow (Brief & spec → Model & draft → QA → Package & deliver)06Contact"What I bring" list + a contact form that opens a pre-filled email07ColophonFooter with nav links, contact details, and a drawing-style title block

Featured projects

Each project below follows the same five-part structure used across the site. Results sections are intentionally left as placeholders — drop in real metrics and outcomes once available.

1. Prosthetic Hand Design

Project overview
A functional prosthetic hand prototype designed to be more accessible and affordable than commercially available alternatives, without sacrificing core hand function — grasping, gripping, and basic finger articulation needed for daily tasks.

Software used
SolidWorks for 3D modeling and assembly of the hand mechanism, including finger linkages and moving joints. AutoCAD for the 2D production drawings used to document parts for fabrication.

Design process


Defined functional requirements: range of motion, grip strength, weight, and target manufacturing cost
Sketched and modeled individual finger and palm components in SolidWorks
Built out the full hand as a constrained assembly, testing joint movement and mechanism feasibility
Iterated on geometry to balance strength, weight, and ease of manufacture
Produced dimensioned AutoCAD drawings for each component to support fabrication
Reviewed and refined the design based on fit, function, or prototype testing


Results
Add: achieved range of motion, weight, estimated cost vs. commercial prosthetics, testing/validation outcomes.

Screenshots
Assembly render (already on site), plus recommended: exploded view of components, a dimensioned AutoCAD drawing, and a photo of the physical prototype if one exists.

2. Portable ECG Monitor Enclosure

Project overview
A compact housing designed for a portable ECG monitoring device, balancing component fit, durability, and ease of use for a handheld medical device.

Software used
FreeCAD for the core enclosure modeling and component layout, SolidWorks for refining geometry and validating fit between internal components and the housing.

Design process


Defined enclosure constraints based on internal components (display, battery, leads/connectors, PCB)
Modeled the housing shell in FreeCAD, iterating on wall thickness, ventilation, and access points
Arranged internal component placement to avoid interference and support serviceability
Cross-checked fit and tolerances in SolidWorks
Produced manufacturing drawings and ran a design validation pass before finalizing


Results
Add: final enclosure dimensions/weight, usability or assembly-time improvements, validation testing outcomes (drop test, fit check, etc.).

Screenshots
Rendered enclosure on stand and cross-section view (already on site), plus recommended: an exploded view of internal components and a dimensioned drawing.

3. Hospital Equipment GIS Mapping

Project overview
A geospatial mapping system for tracking biomedical equipment across healthcare facilities, supporting better visibility into asset location and infrastructure planning.

Software used
QGIS for spatial analysis and map creation, ArcGIS for additional geospatial data visualization and planning support.

Design process


Gathered equipment inventory and facility location data
Built a spatial database linking equipment records to physical locations
Created asset maps in QGIS to visualize equipment distribution across facilities
Used ArcGIS for additional analysis and presentation-ready visualizations
Validated maps against facility records and refined based on planning needs


Results
Add: number of facilities/equipment units mapped, time saved locating equipment, or how the maps informed a planning decision.

Screenshots
No image currently on site. Recommended: a map view showing equipment distribution, or a screenshot of the QGIS/ArcGIS workspace.

4. Ergonomic Wheelchair Redesign

Project overview
A redesign of wheelchair components aimed at improving patient comfort and mobility, grounded in an ergonomic assessment of the original design.

Software used
AutoCAD for 2D technical drawings and dimensioning, Fusion 360 for 3D modeling and rapid prototype iteration.

Design process


Conducted an ergonomic assessment to identify comfort and mobility pain points in the existing design
Modeled redesigned components in Fusion 360, iterating on shape and contact geometry
Produced AutoCAD drawings for fabrication and documentation
Built and tested a prototype based on the redesigned components
Documented findings and prototype specifications


Results
Add: measurable changes (e.g. reduced pressure points, improved range of motion, lighter weight) and prototype testing feedback.

Screenshots
Render of the redesigned grip component (already on site), plus recommended: a before/after comparison with the original design, or a photo of the physical prototype.

Contact info currently in the file


Name: Lynn Garrett
Email: lynngarrett134@gmail.com
LinkedIn: linkedin.com/in/Lynn-Garrett


These appear in four places: the nav logo, the Sheet 03 profile card, the Sheet 06 contact form's mailto target, and the footer/title block. If any of this changes, search the file for the old value and replace all instances.

How the contact form works

There's no backend — the "Send message" button builds a mailto: link from the form fields and opens the visitor's email client addressed to lynngarrett134@gmail.com. No messages are stored or sent automatically; the visitor still has to hit send in their own mail app.

Customizing


Colors/fonts: defined as CSS custom properties near the top of the <style> block (--ink, --blue, --orange, --steel, etc.) and Google Fonts (IBM Plex Sans / IBM Plex Mono) loaded via <link> tags.
Adding a project: copy an existing .project-card block in Sheet 03 and update the project number, title, overview, software tags, and image.
Adding a tool: copy a .tool-card block in Sheet 02.
Section labels: each section's small caps label (e.g. "SHEET 03 — SELECTED WORK") is set in a .sheet-label div at the top of that section, and mirrored in the side ruler at the top of the file — update both if you rename a section.


Known limitations


All content is static; updating project details means editing the HTML directly (no CMS).
The "Results" copy on each project is intentionally general — fill in real metrics/outcomes for stronger case studies.
No analytics or SEO meta tags are included beyond the page <title>.
