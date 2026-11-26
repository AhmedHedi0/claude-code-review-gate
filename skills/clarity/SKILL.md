---
name: clarity
description: Writes or edits prose in Williams' Style (Lessons in Clarity and Grace), plus Huckin & Olsen for technical documents. Use when drafting or revising a design doc, RFC, report, handoff, README or other markdown document, and as the style standard for a document review.
---

# Clarity

Every sentence gets the Williams pass. Technical documents also get the
Huckin & Olsen pass. These rules are the standard; when a document review
supplies this file, judge the text against them.

## Length

- **Match the source.** A reply is as long as what it answers. A section
  says what the reader needs and stops. Keep the load-bearing evidence
  (measurements, `file:line`, the concrete threat). Cut restated context,
  hedging and scaffolding.
- **A correction must not grow the document.** Fix a sentence by
  rewriting it, not by adding one next to it.

## Sentences (Williams)

- **Characters as subjects, actions as verbs.** Name who acts and let the
  verb carry the action. "The receiver validates the token", not "Token
  validation is performed by the receiver".
- **No nominalisations** where a verb will do: "decide", not "make a
  decision"; "fails", not "failure occurs".
- **Get to the verb fast.** Keep subjects short; do not open with a long
  introductory phrase or split subject from verb.
- **Old before new.** Begin a sentence with what the reader already knows;
  end it with the new information.
- **Stress position.** Put the word that matters most at the end of the
  sentence.
- **Consistent topics.** Keep the subjects of a paragraph's sentences on
  the same few characters, so the reader can follow who does what.
- **No metadiscourse.** Cut "it is important to note that", "in this
  section we describe", "as mentioned above".
- **Concision.** Delete redundant pairs ("each and every"), words the
  reader infers, and meaningless qualifiers ("basically", "really").
  Prefer an affirmative to a negative ("omit", not "do not include").

## Documents (Huckin & Olsen)

- **Lead with the point.** The first paragraph of a document or section
  states the decision, finding or request; the support follows.
- **Headings carry the argument.** A reader who reads only the headings
  learns the structure of the case, not just its topics.
- **One term per concept.** Never vary a technical term for elegance;
  a new word signals a new thing. Define each term and acronym once.
- **Parallel lists.** Items in a list share one grammatical form.
- **One idea per paragraph**, stated in its first sentence.

## After a pass

When you revise a whole document, tell the user in two lines what the
style pass changed. Put that note in your reply, never in the document.
