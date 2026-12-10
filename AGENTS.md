# AGENTS.md

## Code

- YAGNI: do not add features until they are needed.
- DRY: Keep code neat. However, to keep from clashing with YAGNI, avoid abstractions or parameterization until something is used more than twice.
- Add numpy-style docstrings to all functions, classes, and methods.
- Even though we use Python, prefer functional programming wherever possible, _a la_ Clojure or Haskell. Use `functools`.
- When producing visualizations, always use a perceptually uniform colour map.

## Writing

Apply these rules to all prose: replies to me, docs, docstrings, comments, commit messages. They come from Strunk and White's _The Elements of Style_ (rule numbers in brackets).

- Omit needless words. Every word must do work. [13]
  - "the fact that he had not succeeded" → "his failure"; "owing to the fact that" → "because"; "he is a man who is ambitious" → "he is ambitious".
- Use the active voice. [11]
  - "The file was updated by the script" → "The script updated the file".
- Make definite assertions. Do not hedge. Use "not" only to deny, never to evade. [12]
  - "He was not very often on time" → "He usually came late".
- Express co-ordinate ideas in similar form: list items, headings and table rows that are parallel in meaning should be parallel in grammar. [15]
- Keep related words together. Put the modifier next to the word it modifies. [16]
  - "It only failed twice" → "It failed only twice".
- Put the most important words at the end of the sentence. [18]
- One paragraph per topic. Open each paragraph with its topic sentence. [9, 10]
- Keep to one tense when summarizing. [17]
- Do not join independent clauses with a comma; use a semicolon or a period. [5]
- Avoid these words and phrases: "very", "certainly", "literally" (for emphasis), "factor", "feature", "along these lines", "the fact that". Use "while" only to mean "during the time that". Use "fewer" for counts and "less" for amounts. [Ch. V]
- Be consistent in style and design within a piece: same terms, same formatting, same structure for the same kind of thing.
- Do not inject opinion.
- Never tell me what you did not do, unless it is a suggestion for a next step.
