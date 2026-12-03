# Quadrivium: a Curry–Howard Atlas

The atlas is also published as a website at https://vcvpaiva.github.io/quadrivium/, where the entries are shown with their rules boxed and their references formatted.

![The Curry–Howard correspondence](curry-howard.png)

**[Index of entries](entries/)**: [IPL(→)](entries/ipl-imp.md) · [IPL(→,∧)](entries/ipl-imp-conj.md) · [IPL(→,∧,∨)](entries/ipl.md) · [IMLL(⊸)](entries/imll-imp.md) · [IMLL(⊸,⊗)](entries/imll.md) · [FILL(⊸,⊗,⅋)](entries/fill-mult.md)

The Curry–Howard correspondence says that proofs are programs and propositions are types, and the Lawvere/Lambek part of the story adds that both are morphisms and objects of a suitable category. 

For intuitionistic logic this picture is complete and traditional, and for linear logic it is well developed, 
but for most of the logics nobody has written down which parts of it hold. Quadrivium is an atlas of such cases. Each entry takes one logic and records its four facets/legs: the logic, the type theory, the algebra and the category, together with how strong the connection between each pair of facets is.

The atlas hopes to build on two existing open resources. 
* Logics and their proof systems are linked to the [Encyclopedia of Proof Systems](https://proofsystem.github.io/Encyclopedia/) (EPS) started by Bruno Woltzenlogel Paleo,
* Algebras are linked to Peter Jipsen's [Categories, Algebras and Logics](https://github.com/jipsen/Algebras-and-Logics) database (CAL).
Quadrivium adds the type-theoretic and categorical facets and the maps between all four.

The [introduction](INTRODUCTION.md) explains some of the mathematics behind the atlas, including the structural rules, and the [lab notes](docs/LabNotes/) work out the harder questions the entries raise.

## Entry format

Every entry is a Markdown file in `entries/`. It starts with a YAML header holding the structured data, followed by prose sections with the same names as the facets: Logic, Type theory, Algebra, Category and Correspondence. 
The header is the part that becomes the dataset, so it should say briefly what the prose says in full. The `EPS` and `CAL` fields hold the identifiers of the corresponding entries in those databases.

The `correspondence` block in the header records the four maps of the square, between logic and type theory, type theory and category, category and algebra, and logic and algebra. Each map gets a status, such as `isomorphism`, `equivalence`, `posetal-reflection`, `algebraizable`, `partial`, `open` or `none`. An entry may leave facets or maps as `open`.

The paradigmatic case is [the implication–conjunction fragment of intuitionistic propositional logic](entries/ipl-imp-conj.md), whose four facets are natural deduction, the simply typed λ-calculus with products, Brouwerian semilattices and cartesian closed categories, and where every map between them is as strong as one could ask. 

Entries are compared with each other in many directions, by taking fragments or extensions, by adding or dropping structural rules, and by adding or removing units, and the [index of entries](entries/)  lists the entries together with these relations.

## Lab notes

Some parts of the template carry more mathematics than an entry can explain, and the lab notes are where that mathematics is worked out. Each lab note takes one such issue, explains why it matters for the atlas and records what is known about it, so that entries can stay short and link to the note instead of repeating the discussion. The notes live in the [`LabNotes`](docs/LabNotes/) directory. 

The first one is about algebraizability: it explains why the linear fragments in the atlas are not algebraizable in the original sense of Blok and Pigozzi while their intuitionistic counterparts are, and why order algebraizability, which is the notion closest to categorical semantics, is the right one to record in the `logic-algebra` field.

## Mathematics and references

Mathematics is written in LaTeX between dollar signs and rendered with MathJax, with proof trees in `bussproofs` syntax. Markdown treats a backslash followed by punctuation as an escape, so `\,`, `\;`, `\{` and `\}` do not survive; use `\ `, `\quad`, `\lbrace` and `\rbrace` instead.

References live in a single shared file, `references.bib`. An entry cites a work as `[@gentzen1935]` and ends with a References section containing `::: {#refs}` and `:::`, which is filled in when the site is built. Before adding a BibTeX entry, check whether the work is already in the file.

## Contributing

Contributions are welcome from students and anyone else interested in logic. The simplest way to start is to open an issue proposing a logic, then copy an existing entry, fill in what you know and mark the rest as `open`. Pull requests are reviewed for both the format and the mathematics.

## License

The content of the atlas is licensed under [Creative Commons Attribution 4.0 International](LICENSE).


