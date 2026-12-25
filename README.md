# PCW Lecture Search

A searchable website of PCW lectures, Gondwana University, Gadchiroli.

**Concept and design:** Dr. Devdatta Tare, Assistant Professor, Post Graduate Teaching Department of Commerce, Gondwana University, Gadchiroli

## Papers covered

- Research Methodology
- Computer Application
- Research and Publication Ethics

Batches: 2021, 2022, 2024 and 2025. In all, 240 lectures by 65 resource persons.

## Features

- Search that tolerates small spelling mistakes
- Linked filters: Paper, Topic, Teacher, Year
- Charts by paper, year, topic and teacher
- Paper carousel
- Recording, content and resource person CV links
- Syllabus, additional reading and 2025 assignment questions

## Files

| File | Purpose |
|---|---|
| `index.html` | The website (design and search) |
| `data.json` | Lecture data |
| `resources.json` | Syllabus, reading list and assignments |

## Run locally

Run `python -m http.server` in this folder and open <http://localhost:8000>. Opening `index.html` directly from disk will not load the data.

## Note

Recordings, content, CVs and study material are hosted on their original sites, and access to them depends on those sites. The data is a copy taken on 25 December 2026.
