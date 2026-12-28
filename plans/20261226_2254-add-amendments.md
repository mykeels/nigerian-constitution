# Plan: Add the constitutional amendments

## Goal

Bring the constitution text up to date with all 27 alteration Acts (2010 - 2026), and make the change history easy to follow for someone who has never seen this repository.

**Status, 27 December 2026:** all 27 Acts are applied. What is left is under [Open questions](#open-questions). Before this work, the repo held the original 1999 text with no alterations.

## How it will be organized

Each part answers a different question:

| Reader's question | Where they look |
| --- | --- |
| What does the constitution say now? | `constitution/` |
| What did each amendment do, and when? | `amendments/` |
| Why does this section read this way? | A note under the section, linking to the Act |
| What exactly changed in the wording? | The git commit for that Act |
| What did the original say? | The `1999-original` git tag |

### Folder structure

```text
README.md                    links to amendments/, states how current the text is
constitution/                current text, all amendments applied
amendments/
  README.md                  timeline of all Acts, and an index by section
  01-first-alteration-2010.md
  02-second-alteration-2010.md
  03-third-alteration-2010.md
  04-fourth-alteration-2017/
    README.md                summary of the 5 Acts
    no-04-state-assembly-funding.md
    no-09-elections-and-party-deregistration.md
    ...
  05-fifth-alteration-2023/
    README.md                summary of the 18 Acts
    no-01-afikpo-and-edda.md
    ...
  06-sixth-alteration-2026.md
```

The Fourth and Fifth Alterations get folders because each is a set of separate Acts.

### `amendments/README.md`

1. **Timeline:** one row per Act, with its number, date in force, what it changed, sections affected, and links to its file and commit.
2. **Index by section:** every altered section and the Acts that changed it, oldest first. For example, section 285: First, Second, Fourth (No. 21), Fifth (No. 10).

### Each Act's file

- Title, Act number, date signed and date in force
- Plain-language summary
- Table of sections affected, linked to the current text
- Full text of the Act
- Source link for the text and each date, and whether it was checked against an official copy

### Notes in the constitution text

One line at the end of each altered section:

```markdown
> **Altered by:** [First Alteration, 2010](../amendments/01-first-alteration-2010.md)
```

Inserted sections use "Inserted by", and replaced ones use "Substituted by". Notes link to the Act and do not repeat the old wording.

### Alternatives not chosen

- **Only an amendments folder, leaving the constitution as it is:** readers would have to combine 27 Acts themselves to know the current law.
- **A full copy of the constitution per alteration:** six near-identical copies to maintain. Git tags give the same result.
- **Old wording struck through in the text:** unreadable for sections altered several times, such as 285.

## Sources for everything

Every Act, date and correction must have a source, recorded in the Act's file and in the commit message. Unofficial copies are marked as such.

## Steps

### 1. Prepare the baseline

- [x] Restore section 168, which is missing from `chapter-vi.md` although the README links to it.
- [x] Compare the repo with a copy of the original 1999 text and fix transcription errors, in separate commits. Known example: "shall not re-appointment" in `chapter-vii.md`. This matters because the Acts alter exact words.
- [x] Tag the result `1999-original`.

### 2. Set up the structure

- [x] Add `amendments/README.md` with the timeline and an empty section index.
- [x] Link to it from the main `README.md` and `ABOUT.md`.
- [x] Add the file format, note format and commit format to `CONTRIBUTION.md`.

### 3. Apply the Acts, in date order

One commit per Act. Each commit contains the Act's file, the changes to the text, the section notes, the table of contents and both amendment indexes.

Commit format: `amend: First Alteration Act, 2010`. Commits keep their real dates; the legal dates go in the message body and the Act's file. Commit links in the timeline are filled in afterwards, once the hashes exist. Merge without squashing, so there is still one commit per Act.

**First Alteration, 2010** (tag `first-alteration`)

- [x] Sections 66, 69, 75, 76, 81, 84, 107, 110, 116, 132, 135, 137, 145, 156, 160, 178, 180, 182, 190, 200, 228, 229, 233, 239, 246, 251, 272, 285; Second, Third and Sixth Schedules

**Second Alteration, 2010** (tag `second-alteration`)

- [x] Sections 76, 116, 132, 178, 233, 239, 246, 285; Sixth Schedule. This Act is written partly as changes to the First Alteration Act, so it must follow it.

**Third Alteration, 2010** (tag `third-alteration`)

- [x] Sections 6, 84, 240, 243, new 254A - 254F, 287, 289, 292, 294, 295, 316, 318; Third and Seventh Schedules

**Fourth Alteration, 2017** (tag `fourth-alteration`)

- [x] No. 27: sections 65, 106, 131 (in force 31 May 2018, before the others)
- [x] No. 4: section 121
- [x] No. 9: sections 134, 179, new 225A
- [x] No. 16: sections 137, 182
- [x] No. 21: section 285

**Fifth Alteration, 2023** (tag `fifth-alteration`)

- [x] Nos. 1 - 5: local government names, First Schedule
- [x] No. 6: section 121; Third Schedule
- [x] No. 8: sections 54, 96, 311
- [x] No. 9: section 254F(2)
- [x] No. 10: section 285
- [x] No. 12: Third Schedule (Secretary of the National Judicial Council)
- [x] No. 15: Second Schedule (correctional services)
- [x] No. 16: Second Schedule (railways)
- [x] No. 17: Second Schedule (electricity)
- [x] No. 23: sections 147, 192
- [x] No. 32: First Schedule (FCT boundary)
- [x] No. 34: section 16, new 16A
- [x] No. 37: section 291
- [x] No. 38: Third Schedule (National Security Council membership)

**Sixth Alteration, 2026** (tag `sixth-alteration`)

- [x] Sections 34, 35, 39, 42, 84, 89, 121, 124, 129, 153, 157, 158, 160, 162, 197, 201, 202, 204, 214 - 216, new 317A, 318; Second, Third and Fifth Schedules

### 4. Check the result

- [x] Compare the text at the end of the Fifth Alteration with PLAC's October 2023 edition, and explain or fix every difference. Points where the copies still disagree are in `amendments/00-original-1999.md` and on the Act pages. Small differences in spelling, punctuation and obvious slips in PLAC's copy were left out.
- [x] Check Fifth Alteration No. 37 against the signed Act.
- [ ] Check Fifth Alteration No. 38 and the Sixth Alteration against the signed Acts, once copies are published.
- [x] Check that every internal link works and that every altered section has a note and an index entry.
- [x] Add "Current as of" with the date and latest Act to the main `README.md`.

## Open questions

- **Fifth Alteration No. 38 (National Security Council):** the number is confirmed by [PLAC's October 2023 edition](https://placng.org/i/wp-content/uploads/2023/11/Constitution-of-the-Federal-Republic-of-Nigeria-1999-Updated.pdf) (page 248). No signed copy found, so its commencement date is not confirmed. The [bill, No. 46](https://placng.org/i/wp-content/uploads/2022/03/Constitution-Alteration-Bills-(5th-Alteration)-February-2022.pdf) (PDF page 169) has the wording.
- **Original 1999 text:** some differences between copies need checking against the 1999 gazette. They are listed in `amendments/00-original-1999.md`.
- **Sixth Alteration:** no signed or gazetted copy has been found, and no Act number. The text is from the [bill sent to the State Houses of Assembly](https://placng.org/i/wp-content/uploads/2026/09/Transmitted-to-State-Legislatures-%E2%80%93-Constitution-Alteration-6th-Alteration-Bill-2026-to-Provide-for-the-Establishment-of-State-Police-Services.pdf). Check it against the gazette once published.
- **Later Acts:** none were found when this was last checked, on 27 December 2026. Other alteration bills are still before the National Assembly.

## Sources

- [PLAC consolidated constitution, to April 2023](https://faolex.fao.org/docs/pdf/nig164561.pdf)
- [First Alteration Act](https://www.wipo.int/wipolex/en/text/497192)
- [Second Alteration Act](https://landwise-production.s3.amazonaws.com/2022/03/Nigeria_Constitution-Second-Alteration_2010.pdf)
- [Third Alteration Act](https://nigerian-constitution.com/third-alteration-act-2010/)
- [Fourth Alteration summary](https://blog.lawpavilion.com/the-hydra-headed-fourth-alteration)
- [Fourth Alteration factsheet](https://placng.org/i/wp-content/uploads/2019/12/Factsheet-on-the-Outcome-of-the-Constitution-Review-Process-in-the-8th-Assembly-2015-2019.pdf)
- [Fifth Alteration factsheet](https://placng.org/i/wp-content/uploads/2024/03/Outcome-of-the-Constitution-Review-Process-in-the-9th-National-Assembly-2019-2023-1.pdf)
- [Fifth Alteration No. 37](https://placng.org/i/documents/constitution-of-the-federal-republic-of-nigeria-1999-fifth-alteration-no-37-act-2023/) (PLAC hosts the other numbered Fifth Alteration Acts; each is linked in `amendments/README.md`)
- [Sixth Alteration bill, PLAC](https://placng.org/i/wp-content/uploads/2026/09/Transmitted-to-State-Legislatures-%E2%80%93-Constitution-Alteration-6th-Alteration-Bill-2026-to-Provide-for-the-Establishment-of-State-Police-Services.pdf)
- [Sixth Alteration bill, SabiLaw](https://sabilaw.org/state-police-service-act-2026/)
