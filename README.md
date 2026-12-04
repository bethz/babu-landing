# BABU — Be A Better yoU

A communication coaching skill for AI assistants that evaluates speaking patterns, executive presence, influence, and behavioral habits from authorized meeting transcripts.

BABU is a growth tool—not a performance score. It grounds coaching in the speaker's own words, celebrates strengths, and gives specific reframes to practice.

**Website:** https://bethz.github.io/babu-landing/  
**Skill:** [`SKILL.md`](SKILL.md)  
**Sample report:** [`examples/sample-report.md`](examples/sample-report.md)

## What BABU evaluates

1. Power Language
2. Specificity
3. Tense Orientation
4. Speaking Dynamics
5. Influence and Framing
6. Executive Presence
7. CEO vs. CTO Voice
8. Audience Calibration
9. Behavioral Awareness

It also performs a 13-pattern behavioral scan, tracks progress over time, and creates a mandatory “What I Say / What I Could Say” reframe table.

## Requirements

- An AI assistant that supports skill or instruction files
- Authorized access to meeting transcripts, such as Microsoft 365 Copilot or WorkIQ
- At least 3–5 transcripted meetings across varied contexts for a useful baseline

BABU does not add access to meeting data. If transcripts are unavailable, the assistant should say so rather than reconstructing dialogue.

## Install

### Copilot-style skill folders

Clone the repository:

```sh
git clone https://github.com/bethz/babu-landing.git
cd babu-landing
```

Copy the skill into your assistant's skill folder.

**macOS / Linux**

```sh
mkdir -p ~/.copilot/skills/babu
cp SKILL.md ~/.copilot/skills/babu/
```

**Windows PowerShell**

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.copilot\skills\babu"
Copy-Item SKILL.md "$env:USERPROFILE\.copilot\skills\babu\"
```

Restart or reset the assistant session after installation. Other assistants can use `SKILL.md` as an instruction file in their preferred skills mechanism.

## Try it

After installation, ask:

```text
Run BABU on my last two weeks of meetings. Use only meetings with transcripts that I am authorized to access. Pull at least three meetings across different contexts, cite the meeting and date for every quote, and give me the complete report with reframes and practice assignments.
```

Other useful requests:

```text
How do I sound with my manager?
```

```text
Evaluate my executive presence across partner and leadership meetings.
```

```text
Am I improving at recommendation-first language and clear closes?
```

```text
Analyze only my concision, specificity, and power language this week.
```

## What a report contains

Every full report includes:

1. Warm welcome and encouragement
2. Report card with evidence and trend arrows when prior data exists
3. Wins with source-attributed quotes
4. Required reframe table
5. 13-behavior scan
6. Executive presence scorecard
7. CEO vs. CTO voice analysis
8. Strongest moments to repeat
9. Three practice assignments
10. Forward-looking coach's note

## Privacy and responsible use

- Analyze only transcripts you are authorized to access.
- Do not publish confidential quotes, customer information, personnel data, or private meeting content.
- Treat speech-to-text errors and speaker attribution as uncertain.
- Do not infer intent, attendance, or conduct from invitations, CC lists, or job titles.
- Use BABU as self-coaching, not as a hidden evaluation system for another person.
- Recommend professional coaching, HR, legal, or mental-health support where the situation calls for it.

## Customize

You can adapt the report cadence, score scale, transcript source, category definitions, and save location. Keep the evidence rules and coaching tone intact so feedback remains useful and fair.

## Repository contents

- [`SKILL.md`](SKILL.md): installable BABU skill
- [`examples/sample-report.md`](examples/sample-report.md): fictional example output
- [`index.html`](index.html): project landing page
- [`CONTRIBUTING.md`](CONTRIBUTING.md): contribution guide
- [`LICENSE`](LICENSE): MIT license

## Contributing

Contributions are welcome. Improve the evaluation framework, report format, installation guidance, accessibility, or fictional examples. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
