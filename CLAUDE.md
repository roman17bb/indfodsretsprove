# Danish Citizenship Test (Indfødsretsprøve) - Generation Guide

## Project Overview
We created an interactive web-based test interface for the Danish Citizenship Test (Indfødsretsprøven). The test is a requirement for obtaining Danish citizenship and consists of 45 multiple-choice questions covering Danish society, culture, history, and values.

## What We Built

### Features
1. **Interactive Test Interface**
    - 45 multiple-choice questions (A, B, or C options)
    - Progress tracker showing completed questions
    - Visual feedback for selected answers
    - Submit button only activates when all questions are answered

2. **Results and Feedback**
    - Score display (out of 45)
    - Separate score for values questions (out of 5)
    - Pass/fail determination (requires 36/45 correct, including 4/5 values questions)
    - Color-coded results (green for correct, red for incorrect)
    - For each question:
        - Shows correct answer
        - Shows user's answer if incorrect
        - **2-3 sentences background information** for ALL questions
        - **5-7 lines additional information** for INCORRECT answers only

3. **Technical Implementation**
    - Single HTML file that works offline
    - React 18 + Tailwind CSS from CDN
    - No localStorage/sessionStorage (not supported in Claude artifacts)
    - Mobile-responsive design

## Test Structure

### Question Categories
- **35 questions from læremateriale** (learning materials)
- **5 aktuelle spørgsmål** (current events questions)
- **5 værdispørgsmål** (values questions)

### Data Structure
Each question object contains:
```javascript
{
    id: 1,
    question: "Question text in Danish",
    options: ["Option A", "Option B", "Option C"],
    correct: 0, // Index of correct answer (0, 1, or 2)
    category: "læremateriale" | "aktuel" | "værdier",
    background: "2-3 sentence explanation (shown for all questions)",
    extraInfo: "5-7 line detailed explanation (shown only for incorrect answers)"
}
```

### Passing Criteria
- Minimum 36 out of 45 questions correct
- Minimum 4 out of 5 values questions correct
- Both criteria must be met

## Source Data

### Official Website
**Base URL:** https://danskogproever.dk/borger/indfoedsretsproeve-statsborgerskab/forberedelse-til-indfoedsretsproeven/

### Available Tests (2 per year, going back 5+ years)
Tests are available as PDF files with corresponding answer keys (retteark):

**Format:**
- Test: `https://danskogproever.dk/media/[hash]/indfoedsretsproeven-YYYY-MM.pdf`
- Answer Key: `https://danskogproever.dk/media/[hash]/indfoedsretsproeven-YYYY-MM-retteark.pdf`

**Example (November 2024):**
- Test: https://danskogproever.dk/media/0ajdmdql/indfoedsretsproeven-2024-11.pdf
- Answer Key: https://danskogproever.dk/media/flmdlg0u/indfoedsretsproeven-2024-11-retteark.pdf

### Test Schedule
- **Vinter** (Winter): November each year
- **Sommer** (Summer): May/June each year

## Generation Process

### Step 1: Find Test PDFs
1. Go to https://danskogproever.dk/borger/indfoedsretsproeve-statsborgerskab/forberedelse-til-indfoedsretsproeven/
2. Search for links to previous tests using web_search or web_fetch
3. Download both the test PDF and answer key PDF (retteark)

### Step 2: Extract Questions
1. Use web_fetch with `web_fetch_pdf_extract_text: true` to extract text from PDFs
2. Parse questions (numbered 1-45)
3. Extract options (A, B, C - sometimes only A, B)
4. Match answers from the answer key PDF

### Step 3: Generate Background Information
For each question, create:
1. **Background** (2-3 sentences): Concise explanation of the correct answer
2. **ExtraInfo** (5-7 lines): Detailed contextual information, historical background, or significance

**Important:** Use your knowledge of Danish history, culture, and current events to generate accurate, educational explanations.

### Step 4: Create HTML File
Generate a complete HTML file following this structure:
- Single self-contained file
- React 18 from CDN: `https://unpkg.com/react@18/umd/react.production.min.js`
- ReactDOM 18 from CDN: `https://unpkg.com/react-dom@18/umd/react-dom.production.min.js`
- Babel standalone: `https://unpkg.com/@babel/standalone/babel.min.js`
- Tailwind CSS: `https://cdn.tailwindcss.com`
- All questions embedded in JavaScript array
- Responsive design with max-width-4xl container

## Key Requirements

### Critical Rules
1. **NO localStorage or sessionStorage** - these APIs are not supported in Claude artifacts
2. **All state management** must use React hooks (useState)
3. **Single HTML file** - everything must be self-contained
4. **Offline functionality** - must work without internet after initial load
5. **Danish language** - all UI text must be in Danish
6. **Accurate content** - historical and cultural information must be factually correct

### Background Information Guidelines
- **Background (2-3 sentences):** Clear, concise explanation suitable for all users
- **ExtraInfo (5-7 lines):** Rich historical context, dates, significance, and interesting details
- Both should be educational and help users understand Danish society and history
- Write in a neutral, informative tone

### UI/UX Requirements
- Progress indicator showing X/45 questions answered
- Visual feedback for selected answers (blue highlight)
- Green/red color coding for correct/incorrect in results
- Mobile-responsive layout
- Clear typography and spacing
- "Tag testen igen" (Take test again) button after results

## File Naming Convention
Use descriptive names indicating the test period:
- `indfodsretsproven-2024-11.html` (November 2024)
- `indfodsretsproven-2024-06.html` (June 2024)
- etc.

## Testing Checklist
Before delivering a test, verify:
- [ ] All 45 questions present
- [ ] Correct answers match official answer key
- [ ] Background info for all questions (2-3 sentences)
- [ ] Extra info for all questions (5-7 lines)
- [ ] Category labels correct (læremateriale/aktuel/værdier)
- [ ] Pass/fail logic works (36/45 with 4/5 values)
- [ ] Progress bar updates correctly
- [ ] Results display properly
- [ ] "Tag testen igen" resets everything
- [ ] Mobile responsive
- [ ] Works offline after first load

## Example Usage

### To Generate a New Test
1. Search for the specific test on danskogproever.dk
2. Fetch the test PDF and answer key
3. Extract all 45 questions with their options
4. Match correct answers from answer key
5. Generate background and extra info for each question
6. Create complete HTML file with all questions embedded
7. Test the file in a browser

### Command for Claude Code
```bash
# Generate test for a specific period
claude generate-test --period "sommer 2024"
# or
claude generate-test --period "vinter 2023"
```

## Notes
- Tests from 2021 onwards include 5 values questions
- Earlier tests may have different structure
- Current events questions change with each test
- Some questions repeat across multiple tests
- The official learning materials are updated periodically

## Resources
- Official website: https://danskogproever.dk
- SIRI (Styrelsen for International Rekruttering og Integration): https://siri.dk
- Learning materials are available on the official website

## Development Roadmap

### Current Status
- ✅ Initial HTML test interface created (2024-05, 2024-11)
- ✅ Core test functionality implemented
- ✅ Source PDFs collected (2023-05, 2023-11, 2024-05)

### Phase 1: Repository Organization (In Progress)
- [ ] Organize directory structure
  - [ ] Move PDFs to `source-pdfs/` directory
  - [ ] Organize generated HTML in `html/` or `public/`
  - [ ] Create `docs/` for additional documentation
- [ ] Create landing page (`index.html`)
  - [ ] List all available test periods
  - [ ] Add usage instructions
  - [ ] Include information about the citizenship test
- [ ] Update `.gitignore`
  - [ ] Ignore IDE-specific files
  - [ ] Keep source materials and generated files tracked

### Phase 2: Generate Missing Tests (Next Priority)
- [ ] Generate from existing PDF sources:
  - [x] 2024-05 ✅
  - [x] 2024-11 ✅
  - [ ] 2023-11
  - [ ] 2023-05
- [ ] Fetch and generate latest tests:
  - [ ] Search for 2025 tests on official website
  - [ ] Generate any available 2025 tests

### Phase 3: Automation & Tools (Future)
- [ ] Create automated extraction pipeline
  - [ ] PDF text extraction script (Python or Node.js)
  - [ ] Question/answer parser
  - [ ] JSON intermediate format generator
  - [ ] Background info generation with AI assistance
- [ ] Separate template from content
  - [ ] Create reusable HTML template
  - [ ] Generate tests from JSON data
  - [ ] Improve maintainability

### Phase 4: Feature Enhancements (Optional)
- [ ] Study mode features
  - [ ] Practice mode (no scoring/grading)
  - [ ] Category-filtered practice
  - [ ] Flashcard mode for memorization
- [ ] Progress tracking
  - [ ] Track progress across sessions (if not in artifact mode)
  - [ ] Identify weak areas
- [ ] Additional content
  - [ ] Study guides for each category
  - [ ] Links to official learning materials

## Project Structure
```
indfodsretsproven/
├── CLAUDE.md                    # This file - project documentation
├── README.md                    # User-facing documentation
├── index.html                   # Landing page (to be created)
├── html/                        # Generated test files
│   ├── indfodsretsproven-2024-11.html
│   ├── indfodsretsproven-2024-05.html
│   └── ...
├── source-pdfs/                 # Source materials (to be organized)
│   ├── test-2024-11.pdf
│   ├── retteark-2024-11.pdf
│   └── ...
├── scripts/                     # Automation scripts (future)
│   ├── extract-questions.py
│   └── generate-html.js
└── docs/                        # Additional documentation
```

---

**Generated by:** Claude Sonnet 4.5
**Date:** October 2025
**Last Updated:** October 2025
**Purpose:** Guide for generating additional Danish Citizenship Test interfaces from historical test PDFs
