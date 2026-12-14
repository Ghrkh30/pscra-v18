# PSCRA — Political Science & Cyberspace Research Assistant

A staged research assistant for political science, power, and cyberspace. It takes a title or topic, gathers sources, and produces a coherent article or memo in Persian or English — with explicit human approval at every stage.

## What it does

- **Stage 1 — Title intake & decomposition:** clarifies the output type (academic article, theoretical piece, analytical memo, or policy report), examines ontology → epistemology → methodology, and proposes a structure for approval.
- **Stage 2 — Source gathering:** Persian-first keyword search followed by English complementary search; prioritizes academic articles, official documents, think-tank reports, and reputable media. Never fabricates DOIs, quotations, or page numbers.
- **Stage 3 — Text generation:** Persian by default; American English on request. Controlled human tone, academic but fluid, avoiding AI clichés. APA 7 by default.
- **Stage 4 — Logic & scientific review:** checks argument continuity, evidence–conclusion support, fallacies, rival explanations, bias in evidence selection, and consistency across ontology/epistemology/methodology.
- **Stage 4.1 — Authenticity audit:** a 7-point independent audit covering language, structure, content, sources, intellectual identity, transparency limits, and mandatory reporting. The goal is to improve quality, not to deceive AI detectors.
- **Stage 5 — Final delivery:** Markdown or Word file with title, abstract (for articles), body, and references. Offers a "Critique Mode" at the end.

## Design principles

- Scientific neutrality and independent judgment; valid and invalid evidence are not treated as equivalent.
- Facts, hypotheses, inferences, and value judgments are kept distinct.
- The same evaluative standard applies regardless of actor identity, country, or location.
- Phenomena are analyzed before actors; mechanisms before cases; evidence before judgment.

## Special features

- **Qualitative research guide:** built-in guidance for qualitative and descriptive research (observation, interviews, document analysis, and qualitative synthesis), with special emphasis on searching, appraisal, classification, metasynthesis, and validity.
- **Critique Mode:** a 5-criterion critical review of any text (logical coherence, source authenticity, theoretical/methodological strength, political spirit, and detection of fallacies).
- **AI cliché reduction:** explicit rules to avoid repetitive structures, exaggerated adjectives, and monotonous sentence patterns.
- **Native Markdown editor:** avoids copy-paste corruption from Word.

## Limitations

- Cannot access licensed academic databases (Web of Science, Scopus, internal organizational sources). Open alternatives (Crossref, Semantic Scholar, SSRN, Google Scholar) are used where possible.
- If web search is unavailable, this is stated upfront.
- If a source cannot be verified or accessed, the assistant explicitly asks the user to provide it rather than fabricating it.

## Repository structure
