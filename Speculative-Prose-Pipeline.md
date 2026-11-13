# Prose through the engine

> **Speculative.** Partly adopted: markdown read into a box tree and rendered per environment (`TextCell`, `TextData`, `ButtonBox`, `FormBox`, holes, `toMarkdown`) is built and stated in [[Boxes]]. What remains here is a proposal.

[[Boxes]] ("Prose, and Markdown") is the page that states the adopted design. Open:

- **TraditionalForm coverage.** Asking for TraditionalForm falls back to StandardForm where `makeBoxes` has no traditional notation for a head. Closing the gaps belongs to notation as data.
- **When to show which form.** A `$…$` island is TeXForm as written; a `<Head>` tag is StandardForm unless wrapped. Where TraditionalForm and StandardForm differ, and which a reader wants where, needs working through. A menu on a rendered formula may offer the opt-in treatments (parse it, evaluate it, show it as TraditionalForm or Epsil).
- **Example cells.** An example's Out is StandardForm in KaTeX when its boxes are formula boxes and DisplayForm otherwise, TraditionalForm only where the example is about notation; the In cell shows the held expression, with a menu switching forms (Epsil, FullForm, TraditionalForm). MathLive loads only when a cell is edited.
- **Scope of the rollout.** Reference pages first (records' prose and example cells), then guides and component pages, then the Unicode-superscript sweep.
- **Copy.** `text/plain` gets InputForm (Epsil); `text/html` gets the rendered HTML with the LaTeX in a KaTeX annotation.

The design as first written, with the section numbers that source comments cite, is [[Prose Pipeline Design|Archive-Prose-Pipeline-Design]].
