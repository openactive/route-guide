# Route Guide Namespace

`ns/rt.jsonld` is the authoritative JSON-LD vocabulary file for the Route Guide namespace (`rt:` = `https://openactive.io/route-guide/ns/`, so a term IRI such as `rt:RouteGuide` expands to `https://openactive.io/route-guide/ns/RouteGuide`).

## Regenerating `ns/rt.jsonld`

When `EditorsDraft/edit.html` changes, regenerate the vocabulary file:

```sh
npm run ns:extract
```

This parses the Route Guide specification source (`EditorsDraft/edit.html`) and extracts:
- `rdfs:Class` terms from “Describing … (`rt:SomeClass`)” sections
- `rdf:Property` terms from the property tables that follow those sections

## Building the namespace website

Generate the static namespace website into `out/ns/`:

```sh
npm run ns:build
```

Outputs:
- `out/ns/index.html`
- `out/ns/<Term>/index.html` (one per class/property)
- `out/ns/assets/namespace.css`

## Publishing

`deploy.sh` runs `npm run ns:build` during the GitHub Pages build, so `out/ns/**` is included in what gets pushed to `gh-pages`.

This follows the core OpenActive vocabulary, which publishes human-readable pages at `https://openactive.io/ns/` and the JSON-LD at `https://openactive.io/ns/oa.jsonld`:

- `https://openactive.io/route-guide/ns/`: human-readable Route Guide vocabulary, one page per term (e.g. `https://openactive.io/route-guide/ns/endPoint/`)
- `https://openactive.io/route-guide/ns/rt.jsonld`: the vocabulary in JSON-LD, for production use

The spec (`EditorsDraft/edit.html`) links each `rt:` term to its page under `https://openactive.io/route-guide/ns/`.
