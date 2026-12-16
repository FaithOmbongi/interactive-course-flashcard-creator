# Interactive Course and Flashcard Creator

Use this skill to **study and check what you understand**. It creates recaps, flashcards, and quizzes for almost any subject, or coaches you live, one question at a time.

Works for school subjects, professional training, and certification exam prep - provide details such as age, grade level, exam/subject/course, or your level.

## What it can do

- **Recaps:** short review notes focused on what you need to remember.
- **Quizzes and assessments:** multiple choice, multi-select, true/false, matching, and short answer, with an answer key and explanations.
- **Practice mode or exam simulation:** get feedback after each answer, or hold all answers until you submit.
- **Live coaching:** the AI asks one question at a time and waits for your answer.
- **Output formats:** Markdown, a self-contained interactive HTML page (works offline), plain text, or Word (`.docx`).

## How it works

1. **It asks a few quick questions.** These cover your goal, subject, level, where the facts should come from, and which file format you want.
2. **It stays grounded.** Choose whether it uses only your materials, checks them against reliable sources, or researches the topic itself. It tells you when something could not be verified.
3. **It builds original questions.** Doesn't copy real exams. It aims for fair questions with believable wrong answers.
4. **It checks its own work.** Before delivering, it reviews coverage, answer keys, and explanations, then gives you a short summary of what was covered and any gaps.

## Example prompts

- "Make 20 flashcards on Introduction to Programming for a 14-year-old."
- "Create a practice quiz from my attached biology notes. Use only my notes."
- "Quiz me live on SQL joins, one question at a time. I'm a beginner."
- "Build an exam simulation for my GitHub Foundations certification and give me a Markdown file."
- "Turn this chapter into a one-page recap and an interactive HTML quiz."

## Get the skill (for any agent)

Via CMD

```bash
npx skills add FaithOmbongi/interactive-course-flashcard-creator
```

Or add it manually to your personal `.agents/skills` folder 👉🏾 copy this repo into one of these folders. The folder name must stay `interactive-course-flashcard-creator`.

1. Open File Explorer (Windows)
2. Change the address bar to `%USERPROFILE%\.agents\skills` and press enter. If the folder doesn't exist, create it.
3. Copy this repo into that folder. The folder name must stay `interactive-course-flashcard-creator`. See the structure below:

```Markdown
interactive-course-flashcard-creator/   (the folder name)
├── SKILL.md
└── references/
    ├── assessment-quality.md
    └── output-formats.md
```

## Tips for best results

- **Share your source material** (notes, a syllabus, an exam guide). The more you provide, the less the AI has to guess.
- **Tell it the level you want**, such as beginner, applied, or advanced.
- **Pick the mode:** practice for learning, exam simulation for testing yourself.
- **Provide any additional context** about yourself or your objectives.
- Quizzes written by AI are study aids. A good score doesn't prove mastery or predict an exam result.

## Contributing

Ideas and fixes are welcome. Please open an issue or a pull request and describe what you would like to change and why.

## License

Released under the [MIT License](LICENSE).