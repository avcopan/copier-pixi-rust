# Rust code style

This file comes from the copier template and is updated by `pixi run copier-update`.

These conventions go beyond what rustfmt and Clippy enforce.
Follow them when writing or reviewing Rust code here, and check new code against them in a review (the `rust-review` skill).

## Item order in a `.rs` file

Put the most important code first, so the file reads top-down:

1. `use` and `mod` declarations
2. The module's main public type and its `impl`, plus trait impls on it (e.g. `Iterator` for `Lexer`)
3. Public free functions built on the main type (e.g. `lex`)
4. Supporting public types (`AtomIndex`, `BondIndex`, `Token`, …)
5. The error type, followed by its `Display` and `std::error::Error` impls
6. Private helpers (`to_u32`, `next_token`, `Scanner`)
7. `#[cfg(test)] mod tests`

## Item order in an `impl` block

1. Constructors: `new` first, then `with_*` and `from_*`
2. Mutators (`add_*`, `remove_*`, `set_*`)
3. Accessors and iterators, which read stored data directly (`atom_count`, `find_bond`, `neighbors`, …)
4. Derived properties, computed from the whole value (`symbols`, `formula`)
5. Algorithms, which search or traverse and return a structure (`bfs_layers`, `components`)

The first three follow std (see the `Vec` docs).
The groups are named by how a method relates to the stored data, not by topic, so a new method has one place to go.
If the algorithms group grows, move it out as a whole to its own `impl` block or module.

In a long `impl` block, head each group with a plain `// Constructors`-style comment followed by a blank line, so it doesn't attach to the next doc comment.
Constructors are associated functions (`MolGraph::from_bonds`), so they go inside the `impl` block, not in a free function next to the type.

Examples: protochem's `src/element.rs`, `src/smiles_lexer.rs` and `src/mol_graph.rs`.

## Invariants, `expect` and panics

- **Validate when data comes in, not when it's used.** A constructor or mutator that can receive bad input returns `Result` (e.g. `MolGraph::add_atom` rejects unknown atomic numbers with `GraphError::UnknownElement`).
  Code that reads the data later can then rely on the invariant.
- **An invariant check is an `expect`, not an `unwrap`.** Word the message as why it should succeed, with "should": `"add_atom should only accept valid atomic numbers"`, `"index should be convertible to u32"`.
- **A public function that panics only if an internal invariant breaks** gets `#[expect(clippy::missing_panics_doc, reason = "...")]`, not a `# Panics` section (no caller can trigger it) and not `#[allow]` (`#[expect]` warns once the lint stops firing).
  A `# Panics` section is for panics the caller can cause, such as an out-of-range index.
- **Don't `filter_map` away values that "can't" be `None`.** If the invariant breaks, a panic is better than a silently wrong result.

## Naming

Inconsistent names make code hard to read, and settling one takes time.
This section collects the naming rules as they are settled, one subsection each, so a name has one right answer.
When a new naming question comes up, settle it with the user (options and a recommendation), then add the result to this file in the copier-pixi-rust template, with its date and the precedent it follows, so that every project gets it.

### Indices and data (atoms, bonds)

Settled 2026-11-18. It follows petgraph and rustworkx, where `node` is the index and `weight` is the data, and it matches protochem's `MolGraph` API.

- **The bare noun is the index.** `atom` is an `AtomIndex` and `bond` is a `BondIndex`, in parameters, locals, closure arguments and error variants (`neighbors(atom)`, `AtomOutOfRange(atom)`).
  This also holds for a plain `usize` that stands for an atom, such as a position in a builder's list.
  The plural is the same: `atoms()` yields indices.
- **More than one index:** `atom1`, `atom2`, `neighbor`. A name that says the atom's role is better than the bare noun: `carbon`, `head`, `opener`.
- **A value that isn't an index is named after its type, never with the bare noun.**
  Use `data` for an atom's data (`AtomData`), `order` for a `BondOrder`, and `atom_kind` and `bond_kind` for the SMILES `AtomKind` and `BondKind`.
  In a `match` arm, name the binding after its variant: `AtomKind::Organic(organic)`, `AtomKind::Bracket(bracket)`.
- **A type that holds an item's data is named `<Item>Data`, not the bare noun** (`AtomData`, not `Atom`), so the type name doesn't read as the index either.
- **A field or collection that holds data says so:** `atom_data: Vec<AtomData>`, `bond_orders`, `atom_kinds`.
- **Accessors are named after what they return** (C-GETTER): `atom_data(atom) -> Option<AtomData>`, `bond_order(bond)`, `atomic_number(atom)`.
  A mutator names its data parameter after the type: `add_atom(&mut self, data: impl Into<AtomData>)`.

```rust
let charges: Vec<i8> = graph
    .skeleton()
    .atoms()
    .map(|atom| graph.atom_data(atom).expect("atoms() should give valid indices"))
    .map(|data| data.charge)
    .collect();
for (bond, order) in graph.skeleton().bonds().zip(&self.bond_orders) { /* ... */ }
```

### Pairs of atoms: `bond_atoms`

Settled 2026-11-18.
A list of atom pairs, one per bond, is `bond_atoms`, never `bonds`, so `bonds` always means bond indices.
That's the name `MolGraph` already uses for its field `bond_atoms: Vec<[AtomIndex; 2]>` and its accessor `bond_atoms(bond)`.
It holds for positions too: `MolGraph::from_bonds(atomic_numbers, bond_atoms: &[[usize; 2]])`, where each argument is a list per atom or per bond named after what it holds.
A method may still be named after the concept (`from_bonds`, like petgraph's `from_edges`), since parameter names aren't API.
Per-bond data is kept in parallel `Vec`s named the same way (`bond_atoms`, `bond_orders`), not as a `Vec` of tuples, with a private `push_bond` that keeps them the same length.

### Single-letter names

Settled 2026-11-18.
A name is a word, except for the letters below, which each mean one thing everywhere:

| letter | means |
|---|---|
| `e` | an error (`map_err(\|e\| ...)`), never an `Element` |
| `f` | the `fmt::Formatter` in a `fmt` impl |
| `i`, `j` | plain integer counters or positions |
| `z` | an atomic number (chemistry's Z) |
| `c` | a `char` or byte in a lexer |

A letter belongs on the list only if the context or a well-known convention fixes its meaning, as `map_err` fixes `e`'s.
`a` and `b` are not on it: atom closures handle indices and data side by side, so a letter would lose the index/data split above, and in graph code `a, b` reads as the two ends of an edge.
Other words: `|atom|`, `|neighbor|`, `|symbol|`, `|&(symbol, count)|`, `graph` (not `g`). Pass a function instead of a closure where one fits: `.map(element::symbol)`, `.map(AtomIndex::new)`.
An algorithm transcribed from a paper may use the paper's letters (`u`, `v`) locally, with a comment that says so and an `#[expect(clippy::min_ident_chars, reason = "...")]`.

To have Clippy enforce the list, set `min_ident_chars = "warn"` under `[workspace.lints.clippy]` in `Cargo.toml`, and in `clippy.toml`:

```toml
allowed-idents-below-min-chars = ["e", "f", "i", "j", "z", "c"]
```

The lint checks only the length, so a review still checks that each allowed letter means what the table says.

## Functional style

Prefer idiomatic `Option`/`Result`/`Iterator` style: combinators, `?`, iterator adapters, `impl Iterator` returns, and collecting into `Result`.
A plain loop is fine where it reads better, and a review says where it does.
