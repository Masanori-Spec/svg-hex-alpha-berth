# SvgHexAlphaBerth

[配布ZIPをダウンロード](./SvgHexAlphaBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Reversible offline compatibility normalization for CSS Color 4
**#RGBA and #RRGGBBAA** paint literals in a limited static SVG profile.
Convert trailing hexadecimal alpha into ordinary #RRGGBB and an explicit
fill-opacity or stroke-opacity value, but only when the effective opacity
is exactly representable as a permitted finite decimal. All geometry,
draw order, other paint properties and non-target source bytes are retained.

All examples are original synthetic static abstract shapes. Python 3
standard library only for the converter, no network, account or external
artwork required.

## Why this exists

CSS Color 4 specifies that the fourth nibble or last byte of the hex
color is alpha. Some older SVG readers do not support this syntax. In our
normal 8x8 preflight, Qt 5.15.15 rendered fill="#11223399" as opaque black.
A separately constructed normal reference with fill="#112233"
and fill-opacity="0.6" displayed (17,34,50,152) at the center pixel.
The latter is close to the ideal (17,34,51,153); finite premultiplication
and renderer quantization are separate from the exact semantic conversion.
This observation does not establish that every reader misinterprets
CSS Color 4.

Let A be the exact alpha code divided by 255 (or the fourth nibble / 15),
and O the existing paint-specific opacity, default 1. The effective
paint opacity is A*O. Change only the hexadecimal literal to the same
RGB components and replace/add the corresponding paint opacity with A*O
if needed. Overall element opacity stays untouched. For example:

- #11223399 -> #112233, fill-opacity=0.6 (exact)
- #abc9 -> #aabbcc, fill-opacity=0.6 (exact)
- #11223380 alone has A=128/255, not a finite decimal, so HOLD
- #11223380 with original fill-opacity=0.51 has effective opacity
  128/500=0.256, exactly representable
- alpha 255: replace only the notation, existing opacity unchanged

The core uses exact rational arithmetic, not floating point. A reduced
fraction has a terminating decimal iff its denominator has no prime
factors except 2 and 5. The output must also fit the selected at-most
12 fractional digits profile. This deliberately rejects approximation,
even where an eight-bit renderer might round an approximation to the same
code. Every 8-bit alpha code is representable when original opacity is
0.51, because the product reduces to alpha_code/500.

Existing SVG editors/converters and manual opacity edits may already
be suitable; some newer browsers/readers directly support the color
syntax. The specific workflow is exact, proof-gated paint separation,
preservation of other data, and byte-identical inverse receipt. It is
different from mask-region flattening or legacy X11 hexadecimal precision
normalization and makes no global novelty claim.

## Quickstart

Choose CSS4 trailing-alpha semantics explicitly; do not use for an
application-specific ARGB convention.

~~~sh
python3 svg_hex_alpha_berth.py check examples/pairs/rect-probe/source.svgdata --css4-trailing-alpha
python3 svg_hex_alpha_berth.py normalize examples/pairs/rect-probe/source.svgdata new.svg new.receipt.json --css4-trailing-alpha
python3 svg_hex_alpha_berth.py restore new.svg new.receipt.json recovered.svgdata
~~~

PASS means all accepted paint transformations are exact and the source
is proven recoverable byte-for-byte. HOLD (exit 2) means an unsupported,
unconfirmed or nonrepresentable condition, altered receipt/output or
I/O issue. It does not declare the SVG generally invalid. No overwrite.
The receipt stores the exact old/new tokens and byte positions within
lines, SHA-256 fingerprints, schema and authority; no full copy of the
raster/geometry. Keep source/output/receipt private as appropriate.
Fingerprints detect changes, not authenticity.

## Deliberately narrow static SVG profile

- ASCII standalone literal root on line 1, exact SVG namespace, integer
  width/height 1..1024, fixed matching viewBox="0 0 width height".
  Root has no other attributes or inherited paint state. One self-closing
  shape per line, optional blank lines, separate closing root, consistent
  LF/CRLF with final newline. 1..512 shapes; file/receipt 1 MiB.
- Explicit rect, circle, ellipse, line with bounded nonnegative integer
  geometry inside the viewport, positive dimensions. Stroke width
  explicit integer 1..32 when used; a line has fill=none and explicit
  stroke. Shapes carry explicit fill. No arbitrary paths, transforms,
  nested groups, text, paint servers, opacity inheritance or CSS.
- Only hex #RGB/#RRGGBB and CSS4 #RGBA/#RRGGBBAA or none.
  Paint-specific and overall opacity plain decimal 0..1 with at most
  12 fractional digits. Inactive-paint opacity is outside scope.
  No CSS style/class/selectors, external references, scripts, animation,
  images, entities, unknown attributes, color functions or named colors.
- Every separated alpha*opacity must be an exact finite decimal within
  the cap. Nonterminating or excessive-precision products HOLD.
  Changes only RGB literal and corresponding fill/stroke-opacity;
  unaffected attributes, geometry, line order, fill/stroke draw order
  and overall opacity preserved. Original source recovered by reversing
  exact semantic patches, fingerprints and canonical replay.
- The static tool is not a general SVG security sanitizer, color-management
  system, or universal renderer. Actual raster pixel rounding remains
  application-dependent.

## Verification

1,201 independent accepted synthetic shape documents: 1,150 changed,
51 unchanged; 4,846 shapes; 2,417 fill and 1,918 stroke alpha separations;
8,263 token/opacity patches; 577,765 original bytes exactly restored.
Independent rational model compares effective paint and every non-target
attribute. Independent long division exhaustively checks all 256 8-bit
and 16 4-bit alpha values across ten existing-opacity cases, 2,720 arithmetic
cases total: 916 exact, 1,804 nonrepresentable HOLD. Separate 31 input
HOLD and 16 restore HOLD; CLI11 checks.

Qt 5.15.15 and Inkscape 1.4: 24 normal candidate/independent normal
reference pairs each rendered at two scales (96 renders per app,
209,260 pixel instances total across 192 renders). Candidate/ref pixels
exact within each app, with hidden RGB canonicalized to zero at alpha
zero. The center probe ideal (17,34,51,153) measured Qt (17,34,50,152)
and Inkscape (17,33,50,153) at both scales. This records quantization,
not a cross-renderer equality claim. Formal native tests read no rejected
source or HOLD input; no color-calibrated display, other reader versions,
complex SVG state, customer demand or performance was tested.

~~~sh
python3 tests/oracle.py fresh
QT_QPA_PLATFORM=offscreen /usr/bin/python3 tests/native.py fresh qt
python3 tests/native.py fresh inkscape
python3 tests/cli_smoke.py fresh
~~~

The native tests require installed Qt/PyQt5, Inkscape and Pillow to
read rendered PNGs. Verify the entire package's deterministic evidence
in the same native versions:

~~~sh
sh tests/verify_release.sh replay
~~~

Sources（配布ZIP内: docs/sources.md）, verification（配布ZIP内: docs/verification.md）.
MIT License; original implementation and synthetic static examples only.
