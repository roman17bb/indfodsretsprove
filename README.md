# Indfødsretsprøven - Interactive Test Interface

Interactive web-based practice tests for the Danish Citizenship Test (Indfødsretsprøven).

## What is this?

This repository contains self-contained HTML files that provide an interactive test-taking experience for people preparing for the Danish Citizenship Test. Each test is based on official past exams with added educational content.

## Available Tests

### 2023
- **[Maj 2023 (Sommer)](html/indfodsretsproven-2023-05.html)** - 45 spørgsmål med forklaringer
- **[November 2023 (Vinter)](html/indfodsretsproven-2023-11.html)** - 45 spørgsmål med forklaringer

### 2024
- **[Maj 2024 (Sommer)](html/indfodsretsproven-2024-05.html)** - 45 spørgsmål med forklaringer
- **[November 2024 (Vinter)](html/indfoedsret-2024-11.html)** - 45 spørgsmål med forklaringer

### How to Use

1. Open [index.html](index.html) in your browser for a landing page with all tests
2. Or directly open any test HTML file in your browser
3. Answer all 45 questions
4. Click "Indsend svar" to see your results
5. Review explanations and expand additional information for each question

## Features

### Test Interface
- 45 multiple-choice questions (A, B, or C)
- Progress tracker showing completed questions
- Visual feedback for selected answers
- Submit button activates only when all questions are answered

### Results & Learning
- Score display (out of 45)
- Separate score for values questions (out of 5)
- Pass/fail determination (requires 36/45 correct, including 4/5 values questions)
- Color-coded results (green for correct, red for incorrect)
- For each question:
  - Correct answer highlighted
  - User's answer (if incorrect) highlighted
  - **2-3 sentence background explanation** for ALL questions
  - **Expandable 5-7 line detailed information** for ALL questions (new feature!)

### Technical Details
- Single HTML files that work offline
- React 18 + Tailwind CSS from CDN
- No localStorage/sessionStorage (works in restricted environments)
- Mobile-responsive design
- All questions and content embedded

## Test Structure

### Question Categories
- **35 læremateriale questions** - From official learning materials
- **5 aktuelle spørgsmål** - Current events questions
- **5 værdispørgsmål** - Values questions (about Danish values)

### Passing Criteria
To pass the official test, you need:
- Minimum **36 out of 45** questions correct
- Minimum **4 out of 5** values questions correct
- **Both criteria must be met**

## Source Materials

All tests are based on official PDF exams and answer keys from:
- https://danskogproever.dk/borger/indfoedsretsproeve-statsborgerskab/forberedelse-til-indfoedsretsproeven/

Source PDFs are stored in the `source-pdfs/` directory.

## Project Structure

```
indfodsretsproven/
├── README.md                    # This file
├── CLAUDE.md                    # Project documentation and generation guide
├── index.html                   # Landing page listing all tests
├── html/                        # Generated interactive test files
│   ├── indfodsretsproven-2023-05.html
│   ├── indfodsretsproven-2023-11.html
│   ├── indfodsretsproven-2024-05.html
│   └── indfoedsret-2024-11.html
├── source-pdfs/                 # Original test PDFs and answer keys
│   ├── test-2023-05.pdf
│   ├── retteark-2023-05.pdf
│   ├── test-2023-11.pdf
│   ├── retteark-2023-11.pdf
│   ├── test-2024-05.pdf
│   └── retteark-2024-05.pdf
└── .gitignore
```

## Development Status

### Completed ✅
- [x] Repository organization (directories, .gitignore)
- [x] Landing page (index.html)
- [x] Generated 2023-05 test with expandable info feature
- [x] Generated 2023-11 test with expandable info feature
- [x] Project documentation

### Pending 🔄
- [ ] Update 2024-05 test to add expandable info feature
- [ ] Update 2024-11 test to add expandable info feature
- [ ] Generate 2025-05 test (PDF available at https://danskogproever.dk)
- [ ] Generate future tests as they become available

## New Feature: Expandable Information

The 2023 tests now include an **expandable information button** for each question in the results. This allows users to:
- See a concise 2-3 sentence explanation for all questions (always visible)
- Optionally expand to view 5-7 lines of detailed historical context and background (user can toggle)

This gives users control over how much detail they want to see, rather than automatically showing extra info only for incorrect answers.

## For Developers

See [CLAUDE.md](CLAUDE.md) for:
- Detailed generation process
- Technical requirements
- Data structure specifications
- Step-by-step guide for generating new tests
- Background information guidelines

## Official Resources

- **Official Website**: https://danskogproever.dk
- **SIRI**: https://siri.dk
- **Learning Materials**: Available on the official website

## About the Test

The Indfødsretsprøve (Citizenship Test) is required to obtain Danish citizenship. It tests knowledge of:
- Danish society and political system
- Danish history and culture
- Current events in Denmark
- Danish values and democratic principles

Tests are held twice yearly:
- **Sommer** (Summer): May/June
- **Vinter** (Winter): November

## License & Disclaimer

These practice tests are for educational purposes only. The official test questions are property of the Danish government. All explanations and educational content have been generated to help test-takers understand Danish society, history, and values.

For the official test and authoritative information, always refer to https://danskogproever.dk.

---

**Generated with Claude Code**
Last updated: October 2025
