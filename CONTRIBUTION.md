# Contribution Guide

We intend for this to be as up-to-date as possible, so there's a lot of help we need to make this so.

A lot of our content is gotten from the [Nigeria Law](https://nigeria-law.org) website. Some of it is in PDF, so it's a bit tasking to copy, paste and format in a readable markdown document.

We'll use issues to mark sections we need help with. If you want to work on an issue, follow this guide:

- Read the Formatting Guide below.

- Assign the Issue to yourself to indicate interest.

- Comment on how you intend to fix the issue to get feedback.

- Fork this Repository

- Make edits or contributions in your Fork

- Create a Pull-Request with "fixes #[issue-no]" somewhere in its title.

- Sit back and watch your PR merged.

## Formatting Guide and Naming Conventions

Please follow these conventions.

- All text files must be in valid markdown format.

- All markdown files except README.md must be in lowercase, with words separated by hyphens.

    E.g. nigerian-constitution.md ✅

    "Nigerian Constitution.md" ❌

    "Nigerian-Constitution.md" ❌

## Amendments and Sources

- Give a source for everything: each Act's text, its dates, and any correction to the constitution text. Prefer official copies, and say so when only an unofficial copy was found.

- Each Act has its own file in `amendments/`, with its number, dates, a summary, the sections affected, the text of the Act and its sources.

- Make one commit per Act, named like `amend: First Alteration Act, 2010`, with the source link in the commit message.

- Add a note at the end of each section an Act changes. Use "Altered by", "Substituted by" for a section that was replaced, or "Inserted by" for a new one:

    ```markdown
    > **Altered by:** [First Alteration, 2010](../amendments/01-first-alteration-2010.md)
    ```

- Keep the numbering when something is removed, and mark it `*(deleted)*`.

- Update the timeline and the index in `amendments/README.md`. After each round of alterations, add a git tag and list it under "Read the constitution as it stood".
