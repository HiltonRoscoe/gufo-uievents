# Clause map

Phase P1 of gUFO-UI Events. Namespace `https://hiltonroscoe.com/ns/gufo/uievents#`, prefix `uievents`. This map is the reference decision for the classes in `ontology/model.ttl`.

## Pinned editions

| Document | Edition | Copy |
|---|---|---|
| UI Events | W3C Working Draft, 21 February 2026 | `references/uievents-wd-2026-02-21.html` |
| UI Events KeyboardEvent key Values | W3C Recommendation, 22 April 2025 | `references/uievents-key-rec-2025-04-22.html` |
| Pointer Events Level 4 | W3C Working Draft, 8 October 2026 | `references/pointerevents4-wd-2026-10-08.html` |
| Pointer Lock 2.0 | W3C Working Draft, 25 February 2026 | `references/pointerlock-2-wd-2026-02-25.html` |

The working drafts are `markup:NormativePublication`. Only the key-values document is `markup:Recommendation`. Each publication is also `markup:HostSpecification` and `markup:defines` one formal language. The ontology license is CC BY 4.0, which is not the copyright policy of the W3C editions.

Nineteen section ids are reused across these files (`title`, `abstract`, `sotd`, `table-of-contents`, `x1-introduction`, `legacy-event-initializers`, `a-acknowledgments`, `contents`, `style-conventions`, `acknowledgements-contributors`, `w3c-conformance`, `w3c-conventions`, `w3c-conformant-algorithms`, `index`, `index-defined-here`, `index-defined-elsewhere`, `references`, `normative`, `informative`). The extractor and the gate key a clause by section id, so each shared id is one clause. The first title in file order is the clause title.

## Leaf rule

A section with no child is a leaf. A section that has children is a leaf when it has a requirement sentence, or when it is encoded as an interface, a conformance class, or a key concept. A pure container (a title, a table of contents, an index, or a references heading) stays a non-leaf when it has children and no requirement sentence.

Coverage status is `encoded` or `recorded`. Algorithms, event order, host-interface extensions, the `code` attribute, `touch-action`, angle conversion, and security or privacy considerations are `recorded`. A before/after sentence is not a new class. Event order is conditional, so a SHACL sequence would freeze one order. Event-B is not part of this phase.

## Reference rows

The first matching test is the row. gUFO and markup are the spine imports and are not rows of this table. Grove, XDM, the function library, and serialization are not cited, so T1 does not apply.

| Document | Cited edition | Ontology and modeled edition | Row |
|---|---|---|---|
| UI Events, 7 September 2024 | working draft of that date, cited by the key-values recommendation | this ontology pins the working draft of 21 February 2026 | T2. Citation. Not an import |
| Pointer Events, 11 February 2026 | working draft of that date, cited by UI Events and by Pointer Lock | this ontology pins the working draft of 8 October 2026 | T2. Citation. Not an import |
| Pointer Lock 2.0, 29 September 2025 | working draft of that date, cited by UI Events | this ontology pins the working draft of 25 February 2026 | T2. Citation. Not an import |
| DOM | DOM Standard, Living Standard | `https://hiltonroscoe.com/ns/gufo/dom#` models DOM Standard Review Draft, 15 June 2020 | T2. Not an import. Not a subclass of `dom:EventObject`. `uievents:UiEvent`, `uievents:KeyboardEvent`, and `uievents:PointerEvent` align with `dom:EventObject`. `uievents:EventFiring` aligns with `dom:EventDispatch` |
| HTML | HTML Standard, Living Standard | `https://hiltonroscoe.com/ns/gufo/html#` models HTML5, W3C Recommendation, 28 October 2014 | T2. Not an import. No Window class |
| HTML 4.01 | HTML 4.01 Specification, 27 March 2018, as dated in Pointer Events | the same HTML ontology and modeled edition | T2. Not an import |
| UAX #15 | 14 August 2024, revision 56 | `https://hiltonroscoe.com/ns/gufo/uax15#` models UAX #15 revision 58, 2026-08-12, Unicode 18.0.0 | T2. Not an import. A key string is not the NFC individual |
| CSS 2.1 | 7 June 2011 | `https://hiltonroscoe.com/ns/gufo/css#` models that recommendation together with the in-place edits of 12 April 2016 and 07 December 2021 | T2. The edition strings differ. Not an import. No CSS property class. `touch-action` is not a CSS 2.1 property |
| CSS Color 3 | W3C Recommendation, 18 January 2022 | the css-core spine names that recommendation as a module; this ontology declares no color class | T4. Not an import |
| CSSOM View | W3C Working Draft, 16 September 2025 | no ontology | T4 |
| CSS Overflow 3 | W3C Working Draft, 7 October 2025 | no ontology | T4 |
| CSS Positioned Layout 3 | W3C Working Draft, 7 October 2025 | no ontology | T4 |
| DOM Level 3 Core | bibliographic date 28 September 2021 | not the DOM review draft of 15 June 2020 | T4. `modeledBy` is not the DOM ontology |
| Web IDL | Living Standard | `gufo-webidl` has no ontology document | T4. No mixin class |
| Infra | Living Standard | no ontology | T4 |
| ECMAScript | undated language specification | no ontology | T4 |
| Fullscreen | Living Standard | no ontology | T4 |
| Touch Events | W3C Recommendation, 10 October 2013 | no ontology | T4. No touch-event class |
| RFC 2119 | March 1997 | no ontology | T4 |
| RFC 8174 | May 2017 | no ontology | T4 |
| WebDriver BiDi | W3C Working Draft, 8 October 2026 | no ontology | T4 |
| KeyboardEvent code Values | W3C Recommendation, 22 April 2025, and Candidate Recommendation, 30 May 2023 | no repository. Two different cited editions | T4. No code-value token |
| The Unicode Standard | latest version | an undated latest-version URL is not an edition match. `gufo-unicode-core` has no ontology document | T4 |

Pointer Events of 8 October 2026 cites UI Events of 21 February 2026, the key-values recommendation of 22 April 2025, and Pointer Lock of 25 February 2026. Those dates are the pins, so they are this ontology, not external imports.

## Modules

| Module | IRI | Contents |
|---|---|---|
| `ontology/foundational.ttl` | the namespace | imports gUFO and markup only. No domain class |
| `ontology/model.ttl` | `#model` | interfaces, key values, pointer state, conformance parties |
| `ontology/model-abox.ttl` | `#model-abox` | the four publications and the sample individuals |
| `ontology/named-keys.ttl` | `#named-keys` | the named key tokens. `NamedKeyValue` is that closed set |
| `ontology/event-types.ttl` | `#event-types` | event type names. The set is not closed |
| `ontology/alignment.ttl` | `#alignment` | `markup:alignsWith` only |
| `ontology/references.ttl` | `#references` | citation records. The reasoner does not load this file |

## What is a class

`UiEvent` is a kind of functional complex. `FocusEvent`, `InputEvent`, `KeyboardEvent`, `CompositionEvent`, and `MouseEvent` are subkinds, and they are mutually disjoint. `PointerEvent` and `WheelEvent` are subkinds of `MouseEvent`. No owner axiom of `MouseEvent` is false of either subclass. A wheel event is not a pointer event.

The firing is an event type, disjoint from the interface object. A host may add event type names, so `EventTypeName` is not an enumeration. The four key locations are an enumeration. Named key tokens are an enumeration. Unicode key strings are disjoint from named tokens. `pointerType` is not an enumeration, because a vendor-prefixed value is still a value.

`PointerCapture` and `PointerLock` are situation types, and they are disjoint. `CoalescedPointerEvents` and `PredictedPointerEvents` are kinds of collection, and they are disjoint.

Element, Document, Window, Navigator, and a Web IDL mixin are not declared. They belong to cited editions this ontology does not import.
