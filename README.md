# LucasBonsjak.github.io
Interactive 3D Robotics CV

An interactive, zero-build 3D portfolio and CV built with Three.js and Tailwind CSS, designed to run directly on GitHub Pages.

Visitors can click any of the four labeled pastel cubes on the lab floor to command a 6-axis robot arm to pick up the cube and bring it to the camera for a full-screen, scrollable view of that CV section.

Bilingual Support (EN / FI): Instant toggle between English and Finnish that dynamically updates both the 3D cube textures and the full-screen reader cards.



Repository Files:
index.html — The complete web application, including the 3D scene, UI, and the embedded CV_DATA configuration block.
LucasBosnjak.BcU_HxgK.avif — portrait photo displayed in the top header and the Profile cube.

How to Edit CV Data

All text, ECTS credits, courses, work roles, and translations live inside a single JavaScript object (CV_DATA) near the top of the <script type="module"> section in index.html.
Press Ctrl + F (or Cmd + F on Mac) and search for:
const CV_DATA = {


Edit the fields inside CV_DATA.cubes for both en (English) and fi (Finnish):

Update ECTS credits: Locate "Completed credits: 126 ECTS" (and "Suoritetut opinnot: 126 opintopistettä (op)") under the education cube and change the number.

Add a new work experience: Copy an existing { role: ..., organization: ..., period: ..., bullets: [...] } block inside experience.content.en.roles (and its Finnish translation in fi.roles), paste it at the top of the list, and update the text.

Add a certificate or course: Add a new { provider: "...", course: "..." } entry under independentCourses or a new item under certifications.
Make sure every string is wrapped in double quotes ("...") and items in a list are separated by a comma (,).

Click Commit changes...

Updating Your Profile Photo:
Upload a new image file to the main folder of this repository.
Either rename the new file to LucasBosnjak.BcU_HxgK.avif, or update profileImage inside CV_DATA.meta in index.html:

Hosting on GitHub Pages
Go to your repository's Settings → Pages.
Under Build and deployment → Source, select Deploy from a branch.
Choose the main branch and / (root) folder, then click Save.
