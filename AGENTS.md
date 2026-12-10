### Questions

If I ask your opinion, do not just immedietly implement your suggestion. Instead, give me your opinion and check in with me.

## Docs

When writing documents of any kind, be extremely brief and concise.
Don't use an overly formal voice unless directed to. 
Use plain, self descriptive language.
Don't include fluff or make otherwise obvious statements. 
Don't be verbose.

## Explaining

When explaining things to me, assume I am technically capable but have not just read the same context you have.

- Lead with what happens and why it matters, in plain language.
- Explain why things are the way they are, not only what they are. Include the reason behind a design choice, a constraint, or a behavior.
- For a bug, explain who can do what, which check is missing, and
  what incorrect outcome follows. Use a short concrete example when helpful.
- Introduce code identifiers and technical mechanisms after explaining
  the problem. Use them to substantiate the explanation.
- Avoid abstract phrases such as "missing cryptographic binding" unless
  you explain exactly which values must match and who must check them.
- Prefer an extra sentence over compressing several ideas into jargon.
- Before sending a finding, check: could the reader explain what goes
  wrong from the opening sentences alone?

Example:
Prefer: "The system checks whether someone paid, but not whether the
person making this proof is the person covered by that payment."

Avoid leading with: "The protocol does not specify the cryptographic
binding needed to carry the registration check into the resulting proof."


