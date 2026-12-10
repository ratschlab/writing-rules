# Contributing to the guides

This page describes how to change a guide or add one. It applies to people and to agents. [How recommendations are selected](sources/README.md#how-recommendations-are-selected) says which advice belongs here. This page says how to get it in. Linter changes also follow [linter/README.md](linter/README.md).

## The guides apply to this repository

Every guide here also governs this repository's own text: the guides, the source lists, the README files and the commit messages. When you add advice, check the existing text against it. In the same change, fix the text that the new advice contradicts. If the repository cannot follow a piece of advice, revise the advice or state the exception where the advice is.

## Steps for a change

1. **Find what exists.** Search the guides for the topic. Extend an existing principle when it already covers the reader and task. Add a principle only for a recurring consequential problem or a distinct task.
2. **Review the literature.** Look for research first, then standards, then maintained practice. Prefer a study of the same reader and task over a famous source on a different one. For each source, resolve the DOI or stable URL, and record what you read: full text, abstract or a secondary summary. Quote a number only if you saw it in the source. State the limit: who was studied and what the source does not show.
3. **Record the sources.** Add them to the source list of the guide they support, with the next free S number. Write the date you checked them at the top of the list. Update the ID ranges in [README.md](README.md) and the ID range and "Cited by" guides in the [source lists table](sources/README.md#source-lists). Never renumber an existing source.
4. **Write the advice.** Put it in one guide and link to it from the others. Give each substantive recommendation its basis label and source, as [README.md](README.md#how-evidence-is-graded) defines them. Label thresholds and workflow choices that no source decides as house judgment. Say where the evidence stops.
5. **Apply the guides to the change.** Read the new text as its readers would, following [Read the draft as each reader](guides/PRINCIPLES.md#read-the-draft-as-each-reader). Check the rest of the repository against the new advice, as described above. Check by hand or with a link checker that every relative link and anchor resolves. If you changed the linter, run its tests.
6. **Get an independent review.** Ask one or more people or agents who did not write the change to review it. Give them the diff and the repository, not your notes or conclusions. Ask for separate passes on citations (does each source say what the text claims?), consistency and overreach (does the change contradict another guide or claim more than its sources?) and usefulness (would a reader act differently?). Verify each finding before fixing it. Rate findings with the [severity scale](guides/ENGINEERING.md#reviews-and-review-replies). Before the maintainer's review, fix every Must. Fix each Should or give a one-line reason for leaving it.
7. **Submit.** Write the commit message as [ENGINEERING.md](guides/ENGINEERING.md#commit-titles-and-bodies) describes. Summarize the evidence in the commit body or the pull request: which claims rest on research, which on practice and which on house judgment. A maintainer reviews the final diff before it reaches `main`.

These steps are **house workflow**.
