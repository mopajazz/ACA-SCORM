# ACA-122 Unit 1: Welcome to Blue Ridge — Web Demo

Portfolio demo of a SCORM 1.2 lesson, deployed as a standalone static site.

**This is the exact same `index.html` that ships in the SCORM package** — no
modifications. The lesson's runtime discovers the LMS API defensively: when no
LMS is present, all tracking calls (`LMSInitialize`, `LMSSetValue`, `LMSCommit`)
no-op gracefully and the lesson runs as a plain website. Quiz scoring, gated
navigation, and the 80% mastery requirement all function normally; scores simply
aren't reported anywhere.

The LMS-delivered version (identical file + `imsmanifest.xml`) reports lesson
status, location for resume, and quiz score to Canvas via SCORM 1.2.

## Deploy

Push to GitHub → import in Vercel → done. No build step, no dependencies.

Part of the ACA-122 Moodle-to-SCORM conversion pipeline at Blue Ridge Community
College. Case study: mopajazz.com
