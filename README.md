# SEM-DOOM — Semester IV Student Hub

A responsive, dark-only student resource website built with plain HTML, CSS and JavaScript. No React, Node.js, npm, build tools or database are required.

## 1. Folder structure

```text
SEM-DOOM/
├── index.html
├── styles.css
├── script.js
├── README.md
└── Sources/
    ├── avengers-doomsday-poster.jpg
    ├── doom-mobile-photo.jpg
    ├── Subject-1/
    │   ├── Syllabus.pdf
    │   ├── Unit-1-Notes.pdf
    │   └── Question-Paper.pdf
    ├── Subject-2/
    ├── Subject-3/
    ├── Subject-4/
    ├── Subject-5/
    └── Subject-6/
```

Create the remaining subject folders and add the PDFs you want to share.

## 2. Add your background images

Place your own chosen images in the `Sources` folder and use these exact filenames:

- `avengers-doomsday-poster.jpg` — desktop/laptop background.
- `doom-mobile-photo.jpg` — mobile background.

Desktop uses the first image. Screens 680px wide or smaller use the mobile image. The website is permanently dark mode; there is no theme switch.

## 3. Add or edit subjects and PDFs

Open `script.js` and find `const SEM_DOOM_DATA`.

Each subject has a name, description and `resources` array. Change the sample subject names and descriptions. For each PDF resource, set:

- `title`: the label shown on the website.
- `type`: use `notes`, `syllabus`, or `papers` for the filters.
- `description`: a short explanation.
- `path`: the relative path to the PDF file.

Example:

```js
{
  title: "Unit 2 Notes",
  type: "notes",
  description: "Important class notes",
  path: "Sources/Subject-1/Unit-2-Notes.pdf"
}
```

Make sure the path and filename match exactly, including capital letters and spaces. Add more resource objects by copying the example and changing the details.

To add another subject, copy one complete subject object in the `subjects` array and edit it.

## 4. Add or edit study links

In the same `script.js`, find the `studyLinks` array. Copy an item and change its title, description, URL and symbol.

Only use trusted `https://` or `http://` links.

## 5. Run the website

1. Keep `index.html`, `styles.css` and `script.js` in the same main folder.
2. Keep the `Sources` folder beside those files.
3. Double-click `index.html` to open it in Chrome or Edge.
4. Click a PDF's **View** button to preview it, or **Download** to save it.

Some browsers restrict PDF previews when a page is opened directly from the file system. If preview does not work, open the folder with a simple local web server or use the Download link.

## 6. Student tools included

- Attendance calculator (uses the target percentage you enter).
- Simple average CGPA calculator (not credit-weighted).
- Marks percentage calculator.
- 25-minute Pomodoro focus timer.
- Subject search and resource filters.
- PDF preview and download.
- Responsive mobile navigation.

## 7. Publish for classmates

You can publish the folder as a static website using a static hosting service such as GitHub Pages. Upload the complete project folder, including `Sources` and all PDFs. Do not rename or omit the referenced files.

## Notes

- The site has no server-side login, private file storage or access control. Any PDF published with the website can be accessed by visitors.
- The background artwork and PDFs must be files you have permission to use and share.
- The site uses Google Fonts when an internet connection is available; fallback fonts are used otherwise.
