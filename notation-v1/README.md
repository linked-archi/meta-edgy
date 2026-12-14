# Linked.Archi EDGY 23 Visual Notation Update

This package is the v1 (circle-based) visual notation set, published at
`https://meta.linked.archi/edgy/notation-v1#`.

It was originally authored as a drop-in replacement for `https://meta.linked.archi/edgy/notation#`.
That namespace is now held by `../edgy-notation.ttl`, the current notation set referenced by the
EDGY metamodel manifest. Both documents defined the same 20 term IRIs, so while they shared a
namespace only one of them could be published — this one won, which meant the current set was
never served. v1 now has its own namespace, matching where its icons publish
(`/edgy/notation-v1/icons/`), and both sets are available side by side.

## Contents

- `edgy-notation-v1.ttl` — the v1 notation set, `edgynotv1:EDGYStandardNotation` (labelled "EDGY 23
  Circle Notation (v1)"), and its visual notation descriptors.
- `icons/*.svg` — composed icons for the 16 elements, referenced by `arch:prefVisNotation`.
- `icons/glyphs/*.svg` — compact element glyphs, referenced by `arch-vis:iconSymbol`. Outcome uses
  `glyphs/target.svg`.

There are no relationship or label SVGs in this package: the relationship descriptors declare no
icon, and labels are not covered.

## Coverage

The package covers the EDGY 23 elements and relationships modelled in Linked.Archi:

- 16 enterprise elements: 4 base elements, 9 facet elements, and 3 intersection elements.
- 3 relationships: Link, Flow, Tree. Their descriptors state line style and end decorations only.

The two labels, Tagging and Metrics, are not covered; the default set, `../edgy-notation.ttl`,
covers them. With this set active, a tool still draws them in the default set's look. The default
set of EDGY's own manifest is one of the fallback layers, so step 2 of the lookup in
`doc/guide/visual-notation-guide.md` (Fallback Logic) finds their descriptors there.

## Visual rules encoded

- Every element is an 80 × 80 circle, rendered `ShapeWithBadge` with its glyph centred inside.
- Base elements use a neutral palette: fill `#F5F5F5`, line `#424242`.
- Identity elements are yellow: fill `#FFF3CD`, line `#FFC107`.
- Architecture elements are blue: fill `#BBDEFB`, line `#2196F3`.
- Experience elements are red: fill `#FFCDD2`, line `#F44336`.
- Organisation, Brand, and Product take the mixed colour of their two parent facets: green (fill
  `#C8E6C9`, line `#4CAF50`), orange (fill `#FFE0B2`, line `#FF9800`), and purple (fill `#E1BEE7`,
  line `#9C27B0`).
- Relationships carry no colour, so renderers draw them black. Link is an undecorated solid line;
  Flow is a solid line with an open arrowhead at the target; Tree uses a filled diamond at the
  source end.

## Mapping

| Concept | Kind | Shape | Fill | Stroke | Preferred icon | Glyph |
|---|---|---|---:|---:|---|---|
| People | Base element | Circle | `#F5F5F5` | `#424242` | `icons/people.svg` | `icons/glyphs/people.svg` |
| Outcome | Base element | Circle | `#F5F5F5` | `#424242` | `icons/outcome.svg` | `icons/glyphs/target.svg` |
| Activity | Base element | Circle | `#F5F5F5` | `#424242` | `icons/activity.svg` | `icons/glyphs/activity.svg` |
| Object | Base element | Circle | `#F5F5F5` | `#424242` | `icons/object.svg` | `icons/glyphs/object.svg` |
| Purpose | Identity facet | Circle | `#FFF3CD` | `#FFC107` | `icons/purpose.svg` | `icons/glyphs/purpose.svg` |
| Story | Identity facet | Circle | `#FFF3CD` | `#FFC107` | `icons/story.svg` | `icons/glyphs/story.svg` |
| Content | Identity facet | Circle | `#FFF3CD` | `#FFC107` | `icons/content.svg` | `icons/glyphs/content.svg` |
| Capability | Architecture facet | Circle | `#BBDEFB` | `#2196F3` | `icons/capability.svg` | `icons/glyphs/capability.svg` |
| Process | Architecture facet | Circle | `#BBDEFB` | `#2196F3` | `icons/process.svg` | `icons/glyphs/process.svg` |
| Asset | Architecture facet | Circle | `#BBDEFB` | `#2196F3` | `icons/asset.svg` | `icons/glyphs/asset.svg` |
| Task | Experience facet | Circle | `#FFCDD2` | `#F44336` | `icons/task.svg` | `icons/glyphs/task.svg` |
| Journey | Experience facet | Circle | `#FFCDD2` | `#F44336` | `icons/journey.svg` | `icons/glyphs/journey.svg` |
| Channel | Experience facet | Circle | `#FFCDD2` | `#F44336` | `icons/channel.svg` | `icons/glyphs/channel.svg` |
| Organisation | Identity × Architecture intersection | Circle | `#C8E6C9` | `#4CAF50` | `icons/organisation.svg` | `icons/glyphs/organisation.svg` |
| Brand | Identity × Experience intersection | Circle | `#FFE0B2` | `#FF9800` | `icons/brand.svg` | `icons/glyphs/brand.svg` |
| Product | Architecture × Experience intersection | Circle | `#E1BEE7` | `#9C27B0` | `icons/product.svg` | `icons/glyphs/product.svg` |
| Link | Relationship | SolidLine: NoDecoration → NoDecoration | n/a | `#000000` | none | none |
| Flow | Relationship | SolidLine: NoDecoration → OpenArrowhead | n/a | `#000000` | none | none |
| Tree | Relationship | SolidLine: FilledDiamond → NoDecoration | n/a | `#000000` | none | none |

The relationship descriptors declare no `lineColor`; `#000000` is what renderers draw for an
uncoloured relationship.

## Selection

The EDGY manifest, `https://meta.linked.archi/edgy/metamodel#EDGY23`, names the default (v2) set,
`https://meta.linked.archi/edgy/notation#EDGYStandardNotation`, with its single `arch:notationSet`.
This set is selected by presentation context: the Overview map reader context,
`https://meta.linked.archi/edgy/presentation-contexts#OverviewMapContext`, names
`https://meta.linked.archi/edgy/notation-v1#EDGYStandardNotation` with `arch:usesNotationSet`.
Because the manifest does not name this set, a tool that loads the manifest has to load the sets its
presentation contexts name as well.

## Deployment notes

[`module.json`](../module.json) mounts this set's `icons/` directory, including `glyphs/`, at `/edgy/notation-v1/icons/`.

The TTL references them by their published URIs:

```text
https://meta.linked.archi/edgy/notation-v1/icons/<name>.svg
https://meta.linked.archi/edgy/notation-v1/icons/glyphs/<name>.svg
```

For local or offline use, resolve `https://meta.linked.archi/edgy/notation-v1/icons/` to this set's [`icons/`](icons/) directory.

The SVG files are newly drawn vector assets aligned to the published EDGY documentation visuals; they are not copied from the gated official EDGY stencil download.
