# Design: a lazy grid

> **Speculative.** Partly adopted: `TableViewBox` over a row source, its web element, the terminal pager and the static reduction are built and stated in [[Boxes]]. What remains here is a proposal.

[[Boxes]] ("Tables over a row source") is the page that states the adopted design. Companion: [[Speculative-Lazy-Engine]].

## Open

- **`collection-table` chrome.** `<notatio-collection-table>` keeps the editors for columns, filter and expression as its own chrome. Once `InputFieldBox` covers those editors the element retires into the box, and its column and carrier logic moves to the kernel side of `RowSource`.
- **Native.** `UITableView`, `RecyclerView` and `LazyColumn` are this box: a data source by index with estimated heights. The row source maps onto them through the `native.Hint -> "list"` path ([[Speculative-Native-Rendering]]), an unknown count onto their paging adapters.
- **Variable row heights.** Graphics cells vary in height. Proposal: a uniform per-column estimate corrected by a running mean, and a per-row height table only where a column declares graphics.
- **Where the row cache lives.** Proposal: rendered boxes cached in the page (evicted far off), elements memoized in the kernel by compute-engine's `elementMemo`, nothing in IndexedDB.
- **Log-scale scrubber** for an infinite count. Proposal: no; the runway plus the jump field is enough, and nobody can read a log scrubber's position.
- **Editing.** Wolfram `TableView` allows it. Proposal: no; a cell editor would be a different head over a `List`, not a lazy view.

The design as first written, with the section numbers that source comments cite, is [[Lazy Grid Design|Archive-Lazy-Grid-Design]].
