---
title: "Two GEDCOMs, One Merge: A Read-Only Comparison Audit"
seoTitle: "GEDCOM Two-File Comparison & Merge Audit Guide | LineageDiff"
description: "A practical read-only workflow for comparing two GEDCOM files before merging: count records, review person matches, score duplicate candidates and log every decision with its evidence."
keyword: "gedcom comparison tool"
targetKeyword: "gedcom comparison tool"
publishDate: 2026-12-20
updatedDate: 2026-12-20
draft: false
category: "GEDCOM Audit"
readingTime: "8 min read"
readMinutes: 8
featuredToolPath: "/tools/merge-duplicate-risk-scorer/"
featuredTool: "/tools/merge-duplicate-risk-scorer/"
faqs:
  - q: "How do I compare two GEDCOM files without changing either one?"
    a: "Export a comparison list from each file, or copy the people, families and sources into a comparison workbook, and keep both original GEDCOM files untouched. Record which file supplied each fact and log the merge decision before you import anything."
  - q: "How many differences are normal between two family trees?"
    a: "There is no normal number. Two files from the same researcher may differ by a few dates; two files from different branches of a family may differ by hundreds of people and sources. What matters is that every difference is reviewed, not that the count is small."
  - q: "What should I do when two records have the same name but different parents?"
    a: "Treat it as a conflict until a source resolves it. Check the birth and death dates, places, siblings, spouses and the source citations. If the parents do not match, the records may describe different people with similar names; hold the merge and look for a birth, marriage or census record."
---

Merging two family files is one of the easiest ways to lose years of research. The import dialog asks a simple question, the combined file looks bigger, and then the duplicate people start to appear: the same ancestor entered twice with two different birth years, a spouse attached to the wrong marriage, a source citation stranded on the duplicate that did not survive the merge. Undoing a merge in a genealogy program is possible, but untangling the consequences is slow.

A read-only comparison flips the order. Before either file changes, you count what each file contains, compare the candidate people side by side, score the duplicate risk and write down the decision. This guide walks through a two-file audit using the free [pre-merge duplicate risk scorer](/lineagediff/tools/merge-duplicate-risk-scorer/) and shows how the comparison fits into a broader GEDCOM review. Both original files stay untouched while you work.

## Start with the file summary

The first comparison is not about people; it is about scope. How many individuals, families, sources and places does each file contain? A file with 1,842 people and 304 sources is not the same kind of file as one with 1,915 people and 188 sources, even if the names overlap heavily. The counts tell you where the merge will add material and where one file is thinner.

| Record type | File A | File B | Only in A | Only in B | Estimated union |
| --- | ---: | ---: | ---: | ---: | ---: |
| Individuals | 1,842 | 1,915 | 128 | 201 | 2,043 |
| Families | 612 | 641 | 18 | 47 | 659 |
| Sources | 304 | 188 | 162 | 46 | 350 |
| Places | 96 | 74 | 31 | 9 | 105 |

The estimated union is not a promise; it assumes every overlapping record is a true match. The “only in A” and “only in B” columns are the records that need a decision. In the example, 128 people appear only in File A and 201 appear only in File B. Some of those may be duplicates that were not matched because the names or dates differ; others may be genuine new people.

Source counts are often the most revealing line. File A has 304 sources and 162 that do not appear in File B; File B has 188 sources and 46 that do not appear in File A. If you merge without reviewing sources, the smaller source set can disappear behind the larger one. Keep source citations attached to the facts, not only to the person record.

## Compare candidate people field by field

A person match is not a name match. Compare the fields that distinguish one person from another: full name, birth date and place, death date and place, parents, spouses and source count. Use the same order for every candidate pair so the review is repeatable.

For candidate pair #014, File A has “Mary Elizabeth Smith,” born 14 March 1866 in Ohio, died 2 January 1948 in Iowa, with parents John Smith and Anna Reed. File B has “Mary E. Smith,” born March 1866 in Ohio, died 1948 in Iowa, with the same parents. The name is a close match, the birth and death are partial matches because the day or month is missing, and the parents agree.

That pattern is common. One file may have a full date from a death certificate while the other has only a year from a headstone. A partial match is not a rejection. It is a prompt to look for the source that completes the date. The comparison view should keep the partial fields visible instead of rounding them into a single “match” flag.

## Score duplicate risk, then decide

A duplicate-risk score helps prioritize the review queue. It weights name similarity, birth year, birth place, parents, spouse and source count, then subtracts for conflicting facts. The result is a match confidence and a merge risk, not an automatic instruction.

Pair #014 scores a high match confidence: the name is close, the birth year and place match, the parents match and there are multiple sources, though the day and month are only partial. Pair #017 has a lower name similarity, fewer matching facts and three conflicts. The researcher should review #016 and #014 first because they are likely duplicates; #017 may be two different people.

A shared external record ID, such as the same Find a Grave memorial or FamilySearch person ID, is strong evidence that both records point to one identity. It still needs a check for contradictory facts. A shared ID with two different sets of parents is not a clean match; it is a data problem to resolve before merging.

## Log the decision, not just the result

The merge audit log is the part most researchers skip. Record the candidate pair, the decision (accept, hold or reject), which file supplied the surviving fact, the reviewer and the evidence. “Accept” with no source is a note for next year's confusion; “Accept because the 1900 census and death certificate agree” is a decision someone else can check.

For a hold, write what evidence would change the decision. “Hold until the birth record for Mary E. Smith in Ohio is found” is actionable. For a reject, note the conflict that killed the match, such as different parents or a death before the recorded birth. The log turns a pile of guesses into a reviewable trail.

| Pair | Decision | Source kept | Reviewer | Evidence |
| --- | --- | --- | --- | --- |
| #014 | Accept | File A | R. Chen | Census and death certificate agree |
| #015 | Hold | Both | R. Chen | Birth place conflict |
| #016 | Accept | File B | M. Ortiz | Marriage record |
| #017 | Reject | File A | R. Chen | Different parents |

## A read-only comparison checklist

1. Save both original GEDCOM files in a read-only folder and work from copies or exports.
2. Count individuals, families, sources and places in each file.
3. Export or enter candidate pairs with name, birth, death, parents, spouse and source count.
4. Compare each field and mark exact, partial, missing or conflicting instead of forcing a yes or no.
5. Score the duplicate risk and order the review queue from strongest to weakest.
6. Record accept, hold or reject with the source kept and the evidence.
7. Merge only after the decision log is complete, then compare the merged file against the log to confirm the accepted facts survived.

## Mistakes that create duplicate people

The first mistake is merging on a name and a birth year alone. Common names repeat across counties and generations; parents, place and source citations are what separate one person from another. The second is importing one file on top of another without a summary. You cannot review what you never counted.

The third is ignoring partial dates. A missing month is not a conflict; it is an invitation to find the record that supplies it. The fourth is letting a shared ID override contradictory parents. The fifth is failing to record which file supplied the surviving fact. Six months later, the merged tree shows one set of facts and nobody remembers which researcher chose them.

A slower first merge often saves a faster second cleanup. The goal is not to avoid merging; it is to merge with evidence and a trail.

## Keep the comparison with the merged tree

A read-only audit is more useful when the workbook sits beside the merged GEDCOM. The file summary shows what was added, the duplicate-risk tab shows what was reviewed, and the audit tab shows why each decision was made. If a cousin later questions a birth date, the answer is in the log rather than in an email chain.

The [LineageDiff GEDCOM Two-File Read-Only Comparison Tool](/lineagediff/pro-kit/) keeps the file summary, match and difference view, duplicate-risk scorer and merge audit log in one offline workbook. The free scorer handles one candidate pair; the kit holds the whole review.

## Frequently Asked Questions

### How do I compare two GEDCOM files without changing either one?

Export a comparison list from each file, or copy the people, families and sources into a comparison workbook, and keep both original GEDCOM files untouched. Record which file supplied each fact and log the merge decision before you import anything.

### How many differences are normal between two family trees?

There is no normal number. Two files from the same researcher may differ by a few dates; two files from different branches may differ by hundreds of people and sources. What matters is that every difference is reviewed, not that the count is small.

### What should I do when two records have the same name but different parents?

Treat it as a conflict until a source resolves it. Check birth and death dates, places, siblings, spouses and citations. If the parents do not match, the records may describe different people with similar names; hold the merge and look for a birth, marriage or census record.
