___

# "sheet#N.xml" file of a project structure

This document describes in detail the persistent OMR data for a sheet.
Here is an example abstract (truncated at `system` level):
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<sheet last-persistent-id="4295" number="1">
    <picture width="2549" height="3299">
        <tables>
            <entry>
                <key>BINARY</key>
                <value path="BINARY.xml"/>
            </entry>
        </tables>
    </picture>
    <scale>
        <line min="2" main="3" max="4"/>
        <interline min="18" main="19" max="19"/>
        <beam main-thickness="10" mean-distance="14.1" sigma-distance="0.3"/>
        <stem main-thickness="2" max-thickness="4"/>
    </scale>
    <skew slope="0.0"/>
    <page id="1" movement-start="true" measure-count="12" delta-measure-id="11">
        <logical-part id="1" staff-count="1" name="Voice"/>
        <logical-part id="2" staff-count="2" name="Piano"/>
        <system id="1" indented="true">
        ...
        </system>
        <system id="2">
        ...
        </system>
        <system id="3">
        ...
        </system>
    </page>
    <glyph-index>
        ...
    </glyph-index>
</sheet>
```

## Structuring of this document

This reference documentation goes through the whole list of *elements* and *attributes* that can be
found in an "sheet#N.xml" file of an Audiveris project:

* An *element* is introduced by a level-2 title,
* An *attribute* by a level-3 title.

All elements descriptions are presented naturally in the same order as these elements appear in a
typical "sheet#N.xml" file.
For a direct access to any element, you can use:

*   The [elements alphabetical index](#elements-alphabetical-index)
*   The [elements location map](#elements-location-map)

## <a name="elements-alphabetical-index"></a>Elements Alphabetical Index

The following **alphabetical** index provides a direct access by *element* name:

[alter],
[alter-head],
[arpeggiato],
[articulation],
[augmentation],
[augmentation-dot],
[barline],
[barlines],
[bar-connection],
[bar-connector],
[bar-group],
[bass],
[beam@scale],
[beam],
[beam-group],
[beam-head],
[beam-hook],
[beams@head-chord],
[beams@small-chord],
[beams],
[beam-stem],
[bottom],
[brace],
[bracket],
[bracket-connector],
[chord-arpeggiato],
[chord-articulation],
[chord-dynamics],
[chord-name],
[chord-name-relation],
[chord-pedal],
[chord-sentence],
[chord-syllable],
[chord-tuplet],
[chord-wedge],
[chords@beam],
[chords@hook],
[clef],
[clef@header],
[clef-key],
[curve],
[degree],
[dot-fermata],
[double-dot],
[dynamics],
[ending],
[ending-bar],
[ending-sentence],
[entry@slots],
[entry@tables],
[exclusion],
[extension-point@beam],
[extension-point@flag],
[extension-point@head],
[fermata],
[fermata-arc],
[fermata-bar],
[fermata-chord],
[fermata-dot],
[fermata-note],
[fingering],
[flag],
[flag-stem],
[free-glyphs],
[fret],
[glyph],
[glyph-index],
[head],
[head-chord],
[head-head],
[head-stem],
[header],
[inter],
[inters],
[interline],
[key@slots],
[key@tables],
[key],
[key@header],
[key-alter],
[key-alters],
[l1],
[l2],
[ledger],
[ledgers],
[ledgers-entry],
[left-barline@measure],
[left-barline@part],
[left-leg],
[line@ending],
[line@scale],
[line@lines],
[lines],
[location],
[logical-part],
[lyric-item],
[lyric-line],
[lyric-lines],
[marker],
[measure],
[median@bar],
[median@connector],
[median@beam],
[mid-barline],
[no-exclusion],
[notes@head-chord],
[notes@rest-chord],
[notes@small-chord],
[ornament],
[p1@bar],
[p1@connector],
[p1@beam],
[p1@ending-line],
[p1@left-leg],
[p2@bar],
[p2@connector],
[p2@beam],
[p2@ending-line],
[p2@left-leg],
[page],
[part],
[part-group],
[pedal],
[picture],
[pivot],
[plucking],
[point],
[relation],
[relations],
[repeat-dot],
[repeat-dot-bar],
[repeat-dot-pair],
[rest],
[rest-chord],
[right-barline],
[right-leg],
[root],
[run-table],
[scale],
[sentence],
[sheet],
[sig],
[skew],
[slot],
[slots],
[slur],
[slur-head],
[slurs],
[small-beam],
[small-chord],
[small-flag],
[small-interline],
[stack],
[staff],
[staff-barline],
[stem@scale],
[stem],
[stem-alignment],
[system],
[tables],
[time@header],
[time-number],
[time-pair],
[time-top-bottom],
[time-whole],
[top],
[tuplet],
[value@slots],
[value@tables],
[voice],
[wedge],
[word],
[words]


## <a name="elements-location-map"></a>Elements Location Map

The elements are presented here in the order they appear in the sheet xml document, with the 
exception of Inter elements and Relation elements which are ordered alphabetically within their
`inters` and `relations` containers respectively.

| Sheet structure
| :-- |
|   [picture]
|   |   [tables]
|   [scale]
|   |   [line](#scale-line)
|   |   [interline]
|   |   [small-interline]
|   |   [beam](#scale-beam)
|   |   [stem](#scale-stem)
|   [skew]
|   [page]
|   |   [logical-part]
|   |   [system]
|   |   |   [stack]
|   |   |   |   [slot]
|   |   |   [part]
|   |   |   |   [staff]
|   |   |   |   |   [lines]
|   |   |   |   |   |   [line](#lines-line)
|   |   |   |   |   [header]
|   |   |   |   |   |   [clef](#header-clef)
|   |   |   |   |   |   [key](#header-key)
|   |   |   |   |   |   [time](#header-time)
|   |   |   |   |   [barlines]
|   |   |   |   |   [ledgers]
|   |   |   |   |   |   [ledgers-entry]
|   |   |   |   |   [notes]
|   |   |   |   [left-barline](#part-left-barline)
|   |   |   |   [measure]
|   |   |   |   |   [left-barline](#measure-left-barline)
|   |   |   |   |   [mid-barline](#measure-mid-barline)
|   |   |   |   |   [right-barline](#measure-right-barline)
|   |   |   |   |   [beam-group]
|   |   |   |   |   [clefs]
|   |   |   |   |   [keys]
|   |   |   |   |   [times]
|   |   |   |   |   [head-chords]
|   |   |   |   |   [rest-chords]
|   |   |   |   |   [flags]
|   |   |   |   |   [tuplets]
|   |   |   |   |   [augmentation-dots]
|   |   |   |   |   [voice]
|   |   |   |   |   |   [slots]
|   |   |   |   [lyric-lines]
|   |   |   |   [slurs]
|   |   |   [part-group]
|   |   |   [free-glyphs]
|   |   |   [sig]
|   |   |   |   [inters] (presented alphabetically)
|   |   |   |   |   [alter]
|   |   |   |   |   [arpeggiato]
|   |   |   |   |   [bar-connector]
|   |   |   |   |   [beam]
|   |   |   |   |   [beam-hook]
|   |   |   |   |   [brace]
|   |   |   |   |   [bracket]
|   |   |   |   |   [bracket-connector]
|   |   |   |   |   [breath-mark]
|   |   |   |   |   [caesura]
|   |   |   |   |   [chord-name]
|   |   |   |   |   [clef]
|   |   |   |   |   [dynamics]
|   |   |   |   |   [ending]
|   |   |   |   |   [fermata]
|   |   |   |   |   [fingering]
|   |   |   |   |   [fret]
|   |   |   |   |   [key-alter]
|   |   |   |   |   [key]
|   |   |   |   |   [lyric-item]
|   |   |   |   |   [lyric-line]
|   |   |   |   |   [marker]
|   |   |   |   |   [ornament]
|   |   |   |   |   [pedal]
|   |   |   |   |   [plucking]
|   |   |   |   |   [repeat-dot]
|   |   |   |   |   [sentence]
|   |   |   |   |   [small-beam]
|   |   |   |   |   [small-chord]
|   |   |   |   |   [small-flag]
|   |   |   |   |   [stem]
|   |   |   |   |   [time-number]
|   |   |   |   |   [time-pair]
|   |   |   |   |   [time-whole]
|   |   |   |   |   [wedge]
|   |   |   |   |   [word]
|   |   |   |   [relations] (presented alphabetically)
|   |   |   |   |   [relation]
|   |   |   |   |   |   [alter-head]
|   |   |   |   |   |   [augmentation]
|   |   |   |   |   |   [bar-connection]
|   |   |   |   |   |   [bar-group]
|   |   |   |   |   |   [beam-head]
|   |   |   |   |   |   [beam-stem]
|   |   |   |   |   |   [chord-arpeggiato]
|   |   |   |   |   |   [chord-articulation]
|   |   |   |   |   |   [chord-dynamics]
|   |   |   |   |   |   [chord-name](#chord-name-relation)
|   |   |   |   |   |   [chord-ornament]
|   |   |   |   |   |   [chord-pedal]
|   |   |   |   |   |   [chord-sentence]
|   |   |   |   |   |   [chord-stem]
|   |   |   |   |   |   [chord-syllable]
|   |   |   |   |   |   [chord-tuplet]
|   |   |   |   |   |   [chord-wedge]
|   |   |   |   |   |   [clef-key]
|   |   |   |   |   |   [containment]
|   |   |   |   |   |   [double-dot]
|   |   |   |   |   |   [ending-bar]
|   |   |   |   |   |   [ending-sentence]
|   |   |   |   |   |   [exclusion]
|   |   |   |   |   |   [fermata-bar]
|   |   |   |   |   |   [flag-stem]
|   |   |   |   |   |   [head-head]
|   |   |   |   |   |   [head-stem]
|   |   |   |   |   |   [key-alters]
|   |   |   |   |   |   [marker-bar]
|   |   |   |   |   |   [no-exclusion]
|   |   |   |   |   |   [repeat-dot-bar]
|   |   |   |   |   |   [repeat-dot-pair]
|   |   |   |   |   |   [slur-head]
|   |   |   |   |   |   [stem-alignment]
|   |   |   |   |   |   [time-top-bottom]
|   [glyph-index]
|   |   [glyph]


## <a name="inter"></a>Inter

Note: The vast majority of elements refer to the `Inter` interface and are in fact sub-classes of
the `AbstractInter` class.
This is the reason why we start the description of all elements by this one and present here the
common characteristics of all `Inter` elements.

An [Inter class] instance formalizes an interpretation of a glyph (or a location in the sheet)
as some musical object. 
`Inter` is just an interface and many classes implements `Inter`.

**Important design remark**: All inter instances are defined under the [inters] element
in the sheet/page/system/[sig] hierarchy, where they appear under their own name.
There is **no inter definition outside the sig**, inter elements are only referenced via their
ID, for example:

* from a [relation] element to reference the source and the target inters
* from a non-inter element such as a [staff]/[notes] list.

children:
[bounds]

### inter.`id`
This ID attribute is the rank of the inter instance within the sheet inter index.
### inter.`grade`
This is the value, between 0.0 and 1.0, assigned to the *intrinsic* quality of the interpretation.
### inter.`ctx-grade`
This is the value, between 0.0 and 1.0, assigned to the *contextual* quality, which depends on the
(intrinsic) grade, possibly augmented by the contribution of supporting elements nearby.
### inter.`frozen`
If present, this attribute signals that the interpretation cannot be challenged any more. 
### inter.`manual`
If present, this attribute signals that the interpretation was created manually by the user. 
### inter.`staff`
If present, this attribute is the reference of the containing staff.
For some Inters, such as `beam` or `stem`, there is not always a unique containing staff.
### inter.`glyph`
If present, this attribute is the reference of the underlying glyph.
Not all Inters have an underlying glyph clearly defined.

## <a name="bounds"></a>[inter]/bounds
Every inter has a bounding box, specified in pixels with respect to the top-left corner of the sheet

### bounds.`x`
Integer abscissa of box left side
### bounds.`y`
Integer ordinate of box top side
### bounds.`width`
Integer box width
### bounds.`height`
Integer box height

## <a name="sheet"></a>sheet
This is the global wrapping element for a [Sheet class].

children:
[picture],
[scale],
[skew],
[page],
[glyph-index] 

### sheet.`number`
Sheet number within containing book. This is a duplication of information, since this number already
appears in the folder name and the file name, but this is meant for clarity.

### sheet.`last-persistent-id`
IDs of instances of `Glyph` and `Inter` (sub-)classes share the same scope within their containing 
sheet.
This attribute provides the last ID used so far in this sheet scope, so the next registered instance
of either `Glyph` or `Inter`, if any in the following step, will be assigned the next ID value.

## <a name="picture"></a>[sheet]/picture
Information about the sheet image and its various tables available in a [Picture class] instance.

children:
[tables]

### picture.`width`
Picture width, in pixels

### picture.`height`
Picture height, in pixels

## <a name="tables"></a>[sheet]/[picture]/tables
Map of available run tables.

children:
[entry](#tables-entry)

## <a name="tables-entry"></a>[sheet]/[picture]/[tables]/entry
One entry per table

children:
[key](#tables-key),
[value](#tables-value)

## <a name="tables-key"></a>[sheet]/[picture]/[tables]/[entry](#tables-entry)/key
Entry key (`BINARY` or `HEAD_SPOTS`)

## <a name="tables-value"></a>[sheet]/[picture]/[tables]/[entry](#tables-entry)/value
Entry value

### value.`path`
Path to the corresponding XML file within the sheet folder.

<!-- scale -->

## <a name="scale"></a>[sheet]/scale
All sheet scaling informations are gathered in an instance of [Scale class].
```xml
<scale>
    <line min="2" main="3" max="4"/>
    <interline min="18" main="19" max="19"/>
    <beam main-thickness="10" mean-distance="14.1" sigma-distance="0.3"/>
    <stem main-thickness="2" max-thickness="4"/>
</scale>
```

children:
[line](#scale-line),
[interline],
[small-interline],
[beam](#scale-beam),
[stem](#scale-stem)

## <a name="scale-line"></a>[sheet]/[scale]/line
Staff line thickness, as a triplet of integer values in [LineScale class].
### line.`min`
Minimum value
### line.`main`
Most frequent value
### line.`max`
Maximum value

## <a name="interline"></a>[sheet]/[scale]/interline
Typical staff interline, value measured from line center to line center.
It is a triplet of integer values in [InterlineScale class].
### interline.`min`
Minimum value
### interline.`main`
Most frequent value
### interline.`max`
Maximum value

## <a name="small-interline"></a>[sheet]/[scale]/small-interline
The sheet may exhibit two populations of staves (one smaller, one larger).
In such case this `small-interline` element is present and describes the smaller size,
while the standard `interline` element describes the larger size.
### small-interline.`min`
Minimum value
### small-interline.`main`
Most frequent value
### small-interline.`max`
Maximum value

## <a name="scale-beam"></a>[sheet]/[scale]/beam
Scaling of beams within the sheet, as a [BeamScale class] instance.
### beam.`main-thickness`
Most frequent integer value of (vertical) thickness of beams.
### beam.`extra`
This boolean is present if the SCALE step was not able to detect a histogram peak likely to
correspond to beams. In that case, a `main-thickness` value is simply extrapolated from sheet
`line` and `interline` values.
### beam.`mean-distance`
Average, as a double, of vertical distance (center to center) between two successive beams in the 
same group.
### beam.`sigma-distance`
Standard deviation, as a double, of vertical distance (center to center) between two successive 
beams in the same group.

## <a name="scale-stem"></a>[sheet]/[scale]/stem
Scaling of stems thickness within the sheet, as a [StemScale class] instance.
### stem.`mean-thickness`
Most frequent integer value of (horizontal) thickness of stems.
### stem.`max-thickness`
Maximum integer value of (horizontal) thickness of stems.

## <a name="skew"></a>[sheet]/skew
Global rotation of the sheet, as a [Skew class] instance.

### skew.`slope`
Average value (as a double) of observed tangent of rotation angle. 
Value is positive for clockwise rotation angle.

<!-- page -->

## <a name="page"></a>[sheet]/page
A [Page class] instance is a sequence of systems in the sheet that belong to the same movement.

Generally there is exactly one page per sheet.
But an invalid sheet will contain no page at all.
And a sheet with a movement start in the middle of the sheet will contain two pages.
For details, see https://github.com/Audiveris/audiveris/wiki/Main-Concepts#containers

children:
[logical-part],
[system]

### page.`id`
Rank of this page in the containing sheet
### page.`movement-start`
This boolean indicates if the first system in the page is a movement start (system is left indented).
### page.`measure-count`
Number of measures in this page
### page.`measure-delta-id`
Increase of measure ID in this page (sometimes smaller than `measure-count`)

## <a name="logical-part"></a>[sheet]/[page]/logical-part
Describes a [LogicalPart class] detected in this page (and implemented by `part` elements in page systems)
### logical-part.`id`
Rank of the logical part in page
### logical-part.`staff-count`
Number of staves in this logical part
### logical-part.`name`
Name, if any, assigned to this logical part

<!-- system -->

## <a name="system"></a>[sheet]/[page]/system
Describes a system in page as an instance of [SystemInfo class].
```xml
<system id="1" indented="true">
    <stack id="0" left="377" right="745" special="PICKUP" expected="1/2" duration="1/16">
        ...
    </stack>
    <stack id="1" left="745" right="1279" expected="1/2" duration="1/2">
        ...
    </stack>
    <stack id="2" left="1279" right="1868" expected="1/2" duration="1/2">
        ...
    </stack>
    ...
    <part id="1" name="Voice">
        ...
    </part>
    ...
    <part id="2" name="Piano">
        ...
    </part>
    <free-glyphs> ... </free-glyphs>
    <sig>
        ...
    </sig>
</system>
```

children:
[stack],
[part],
[part-group],
[free-glyphs],
[sig]

### system.`id`
Rank of this system in containing `sheet` (rather than in containing `page`).

### system.`indented`
This boolean indicates if the system is left indented (indicating a movement start and thus
leading to a new page).
By definition, this can only happen in the very first system in the page (but not necessarily the
first system in sheet).

<!-- stack -->

## <a name="stack"></a>[sheet]/[page]/[system]/stack
As a `measure` is strictly speaking vertically limited by its enclosing `part`, a `measure stack`
implemented by [MeasureStack class] is a vertical stack of aligned measures in a `system`, going from 
system top staff to system bottom staff.

Vertical alignments within a stack (thus across parts) are typically used to help detect time slots
by the `RHYTHMS` step.

```xml
<stack id="0" left="377" right="745" special="PICKUP" expected="1/2" duration="1/16">
    <slot id="1" x-offset="290" time-offset="0"/>
</stack>
```

```xml
<stack id="8" left="874" right="1610" expected="1" duration="1">
  <slot id="1" x-offset="48" time-offset="0"></slot>
  <slot id="2" x-offset="129" time-offset="1/8"></slot>
  <slot id="3" x-offset="234" time-offset="1/4"></slot>
  <slot id="4" x-offset="311" time-offset="3/8"></slot>
  <slot id="5" x-offset="388" time-offset="1/2"></slot>
  <slot id="6" x-offset="447" time-offset="7/12"></slot>
  <slot id="7" x-offset="501" time-offset="2/3"></slot>
  <slot id="8" x-offset="556" time-offset="3/4"></slot>
  <slot id="9" x-offset="639" time-offset="7/8"></slot>
</stack>
```

children:
[slot]

### stack.`id`
Integer part of measure (stack) ID within the containing `page`.

Special cases:

* Value can be 0 for a *pickup* measure (stack).

* First and second halves of a repeat measure (stack) can share the same integer value
(displayed as `n` for *first half* and `Xn` for *second half*).

* A *cautionary* measure, at the very right of a system, shares the same integer value of the
measure just before, but will be displayed with a "C" suffix, such as `nC`.

### stack.`left`
Minimum left abscissa, across all stack staves

### stack.`right`
Maximum right abscissa, across all stack staves

### stack.`special`
This attribute indicates a special measure (stack)
(`PICKUP`, `FIRST_HALF`, `SECOND_HALF` or `CAUTIONARY`)

### stack.`expected`
Theoretical rational value of measure stack duration, based on time signature

### stack.`duration`
Actual rational value of measure stack duration, based on measure (stack) content

### stack.`excess`
If present, rational value of measure stack excess duration

### stack.`abnormal`
If present, this boolean signals that stack is abnormal with respect to its slots timing

### stack.`repeat`
A `repeat` attribute is present when the measure (stack) contains a repeat sign
(value can be `LEFT` or `RIGHT` or both).

## <a name="slot"></a>[sheet]/[page]/[system]/[stack]/slot
Definition of a time [Slot class] in the measure stack.
### slot.`id`
Rank of time slot within containing stack
### slot.`x-offset`
Integer abscissa offset since measure start
### slot.`time-offset`
Rational value of time offset since measure start
### slot.`suspicious`
Boolean value that indicates that this time slot is suspicious, and the containing stack will be 
flagged as abnormal.

<!-- part -->

## <a name="part"></a>[sheet]/[page]/[system]/part
A physical [Part class] (sequence of staves, related to a single instrument) in a system.

```xml
<part id="1" name="Voice">
    <staff id="1" left="378" right="2397">
        ...
    </staff>
    ...
    <left-barline>
        <staff-barline>8</staff-barline>
    </left-barline>
    <measure id="0">
        ...
    </measure>
    <measure id="1">
        ...
    </measure>
    ...
</part>
```
children:
[staff],
[left-barline](#part-left-barline),
[measure],
[lyric-lines],
[slurs]

### part.`id`
Initially, this `id` is set as the rank of this part within the containing system.
Later, when logical parts are defined during PAGE step, it is set as the `id` of the corresponding
logical part.
### part.`name`
Optional attribute, fed with part name OCR'ed on left side of the part.
### part.`dummy`
This optional boolean indicates that the physical `part` is just a placeholder, to be filled 
on-the-fly with dummy measures (each with just a whole rest) when score is exported to MusicXML
format.

<!-- staff -->

## <a name="staff"></a>[sheet]/[page]/[system]/[part]/staff
A [Staff class] instance (with imposed number of 5 lines today), and all its related material.

```xml
<staff id="1" left="378" right="2397">
  <lines>
    ...
  </lines>
  <header start="379" stop="591">
    <clef>149</clef>
    <key>193</key>
    <time>265</time>
  </header>
  <barlines>8 12 14 16 18</barlines>
  <notes>4940 4946 4951 4955</notes>
</staff>
```
children:
[lines],
[header],
[barlines],
[notes]

### staff.`id`
Staff ID as its rank within the containing `sheet`.
### staff.`left`
Integer abscissa value for staff left side (middle of starting barline or beginning of lines).
### staff.`right`
Integer abscissa value for staff right side (middle of ending barline or end of lines).
### staff.`short`
Boolean value to indicate that this staff does not fill the whole sheet width, because of systems
arranged side-by-side.
### staff.`small`
Boolean value to indicate that this staff has a smaller height that others.
This happens when two populations of staff heights have been detected by the SCALE step.

## <a name="lines"></a>[sheet]/[page]/[system]/[part]/[staff]/lines
Element `lines` is a wrapper for the (generally 5) `line` sub-elements.

children:
[line](#lines-line)

## <a name="lines-line"></a>[sheet]/[page]/[system]/[part]/[staff]/[lines]/line
Element `line` represents a [StaffLine class] instance.

```xml
<line thickness="3.3" glyph="214">
  <point x="303" y="492"></point>
  <point x="380" y="491.5"></point>
  <point x="455" y="492.5"></point>
  <point x="524.8" y="491.2"></point>
  <point x="634" y="491.2"></point>
  <point x="743" y="491.5"></point>
  <point x="815.2" y="491.2"></point>
  <point x="888" y="491.5"></point>
  <point x="960" y="491.5"></point>
  <point x="1031.5" y="491.5"></point>
  <point x="1106.1" y="491"></point>
  <point x="1178" y="491"></point>
  <point x="1251" y="491"></point>
  <point x="1348" y="491"></point>
  <point x="1444" y="491"></point>
  <point x="1541" y="491"></point>
  <point x="1614" y="491"></point>
  <point x="1686" y="491"></point>
  <point x="1759" y="491"></point>
  <point x="1831" y="491"></point>
  <point x="1899" y="491"></point>
</line>
```
children:
[point]

### line.`thickness`
Average thickness (as a double) of the staff line.
### line.`glyph`
ID of the underlying glyph.

## <a name="point"></a>[sheet]/[page]/[system]/[part]/[staff]/[lines]/[line](#staff-line)/point
Each defining point, as an instance of [Point2D class], for the staff line.
(someday, we should reduce the number of defining points when staff line is really straight)
### point.`x`
Point abscissa (as a double)
### point.`y`
Point ordinate (as a double)

<!-- header -->

## <a name="header"></a></a>[sheet]/[page]/[system]/[part]/[staff]/header
This element describes the staff header ([StaffHeader class]), generally composed of the horizontal 
sequence of a clef, perhaps followed by a key signature, perhaps followed by a time signature.

```xml
<header start="379" stop="591">
  <clef>149</clef>
  <key>193</key>
  <time>265</time>
</header>
```
children:
[clef](#header-clef),
[key](#header-key),
[time](#header-time)

### header.`start`
Integer abscissa at beginning of header area
### header.`stop`
Integer abscissa at end of header area

## <a name="header-clef"></a>[sheet]/[page]/[system]/[part]/[staff]/[header]/clef
Reference to a [clef] element.

## <a name="header-key"></a>[sheet]/[page]/[system]/[part]/[staff]/[header]/key
Optional reference to a [key] signature.

## <a name="header-time"></a>[sheet]/[page]/[system]/[part]/[staff]/[header]/time
Optional reference to a time signature ([time-pair] or [time-whole]).

## <a name="barlines"></a>[sheet]/[page]/[system]/[part]/[staff]/barlines
List of references to [barline] elements for this staff, ordered by abscissa.

<!-- ledgers -->

## <a name="ledgers"></a>[sheet]/[page]/[system]/[part]/[staff]/ledgers
This optional element defines all ledgers for the staff, organized according to their vertical 
position with respect to the staff.
```xml
<ledgers>
  <ledgers-entry index="-1">1472 1474</ledgers-entry>
  <ledgers-entry index="1">1486 1484</ledgers-entry>
</ledgers>
<ledgers>
```
children:
[ledgers-entry]

## <a name="ledgers-entry"></a>[sheet]/[page]/[system]/[part]/[staff]/[ledgers]/ledgers-entry
There is one entry per vertical position with respect to staff, ordered by increasing index value.
One entry is a list of references to [ledger] elements, ordered by abscissa.

### ledgers-entry.`index`
Ledger staff-relative position: -1, -2, -3, etc above the staff and 1, 2, 3, etc below the staff

## <a name="notes"></a>[sheet]/[page]/[system]/[part]/[staff]/notes
List of references to notes ([head] and [rest]) that relate to this staff.

## <a name="part-left-barline"></a>[sheet]/[page]/[system]/[part]/left-barline
Optional element to define the logical barline, if any, on left side of the part.
A part logical barline ([PartBarline class]) is a vertical sequence of one or several staff logical 
barlines, one for each staff within this part.
```xml
<left-barline>
  <staff-barline>24 26</staff-barline>
  <staff-barline>50 52</staff-barline>
</left-barline>
```
children:
[staff-barline]

## <a name="staff-barline"></a>[sheet]/[page]/[system]/[part]/[left-barline](#part-left-barline)/staff-barline
A staff logical barline ([StaffBarline class]) is a horizontal sequence of one or several (staff) 
physical barlines ([BarlineInter class]).
This element value is the sequence of related physical `BarlineInter` instances IDs.

For example a double barline will give a logical barline composed of two physical barlines.

A physical back-to-back barline configuration (typical a thin-thick-thin sequence) will lead to
two logical barlines (first for thin-thick, and second for thick-thin). In that case, the physical 
thick `BarlineInter` instance in the middle is shared by the two logical barlines.

<!-- measure -->

## <a name="measure"></a>[sheet]/[page]/[system]/[part]/measure
This element represents the content of an instance of [Measure class], delimited vertically by first
and last staves of the containing part and horizontally by left and right barlines (usually).

```xml
<measure id="1">
  <right-barline>
    <staff-barline>12</staff-barline>
  </right-barline>
  <beam-group id="1">1299</beam-group>
  <clefs>192</clefs>
  <keys>236</keys>
  <head-chords>4766 4767</head-chords>
  <rest-chords>5988</rest-chords>
  <voice id="1">
    <slots>
      <entry>
        <key>1</key>
        <value chord="4766" status="BEGIN"></value>
      </entry>
      <entry>
        <key>2</key>
        <value chord="4766" status="CONTINUE"></value>
      </entry>
      <entry>
        <key>3</key>
        <value chord="4767" status="BEGIN"></value>
      </entry>
      <entry>
        <key>4</key>
        <value chord="4767" status="CONTINUE"></value>
      </entry>
      <entry>
        <key>5</key>
        <value chord="5988" status="BEGIN"></value>
      </entry>
      <entry>
        <key>6</key>
        <value chord="5988" status="CONTINUE"></value>
      </entry>
      <entry>
        <key>7</key>
        <value chord="5988" status="CONTINUE"></value>
      </entry>
      <entry>
        <key>8</key>
        <value chord="5988" status="CONTINUE"></value>
      </entry>
    </slots>
  </voice>
</measure>
```

children:
[left-barline](#measure-left-barline),
[mid-barline](#measure-mid-barline),
[right-barline](#measure-right-barline),
[beam-group],
[clefs],
[keys],
[times],
[head-chords],
[rest-chords],
[flags],
[augmentation-dots],
[tuplets],
[voice]

### measure.`id`
This information duplicates the ID defined at measure stack level.

## <a name="measure-left-barline"></a>[sheet]/[page]/[system]/[part]/[measure]/left-barline
This ([PartBarline class]) element exists only in the rare case when the measure has a dedicated 
logical barline on the left side (which is neither the part left-barline if any, nor the 
right-barline of the preceding measure).

Same as [part/left-barline](#part-left-barline)

## <a name="measure-mid-barline"></a>[sheet]/[page]/[system]/[part]/[measure]/mid-barline
This element defines a logical barline in the middle of the measure.

Same as [part/left-barline](#part-left-barline)

## <a name="measure-right-barline"></a>[sheet]/[page]/[system]/[part]/[measure]/right-barline
This element defines the logical barline on the right side of the measure, which is the case for
a vast majority of measures.

Same as [part/left-barline](#part-left-barline)

## <a name="beam-group"></a>[sheet]/[page]/[system]/[part]/[measure]/beam-group
A "group" of beams ([BeamGroup class]) is a set of beams inter-connected via stems.
Each beam-group element is a list of references to the beams (subclasses of [AbstractBeamInter class])
contained in the group.
### beam-group.`id`
Rank of this beam group within containing easure.
### beam-group.`multi-staff`
This boolean indicates that the beam group spans several staves.

## <a name="clefs"></a>[sheet]/[page]/[system]/[part]/[measure]/clefs
Optional list of references to all the [clef] inters contained in this measure, ordered by abscissa.

## <a name="keys"></a>[sheet]/[page]/[system]/[part]/[measure]/keys
Optional list of references to the [key] inters contained in this measure, at most one per staff.

## <a name="times"></a>[sheet]/[page]/[system]/[part]/[measure]/times
Optional list of references to the [time] inters contained in this measure, one per staff.

## <a name="head-chords"></a>[sheet]/[page]/[system]/[part]/[measure]/head-chords
List of references to the [head-chord] inters in this measure.

## <a name="rest-chords"></a>[sheet]/[page]/[system]/[part]/[measure]/rest-chords
List of references to the [rest-chord]inters in this measure.

## <a name="flags"></a>[sheet]/[page]/[system]/[part]/[measure]/flags
List of references to [flag] inters in this measure.

## <a name="augmentation-dots"></a>[sheet]/[page]/[system]/[part]/[measure]/augmentation-dots
List of references to [augmentation-dot] inters in this measure.

## <a name="tuplets"></a>[sheet]/[page]/[system]/[part]/[measure]/tuplets
List of references to [tuplet] inters in this measure.

<!-- voice -->

## <a name="voice"></a>[sheet]/[page]/[system]/[part]/[measure]/voice
Defines a voice ([Voice class]) in the containing measure.
```xml
<voice id="2">
    <slots>
        <entry>
            <key>5</key>
            <value chord="3265" status="BEGIN"/>
        </entry>
        <entry>
            <key>6</key>
            <value chord="3265" status="CONTINUE"/>
        </entry>
        <entry>
            <key>7</key>
            <value chord="3265" status="CONTINUE"/>
        </entry>
        <entry>
            <key>8</key>
            <value chord="3265" status="CONTINUE"/>
        </entry>
    </slots>
</voice>
```
### voice.`id`
Integer ID, unique within the containing measure. May be modified when voices are re-aligned with 
preceding and following measures.
### voice.`whole-rest-chord`
If a voice is assigned to a whole/multi rest, then this [rest-chord] is referenced by the voice, 
and the slots table is left empty.

## <a name="slots"></a>[sheet]/[page]/[system]/[part]/[measure]/[voice](#voice)/slots
Map that provides chord information for each time slot.
## <a name="slots-entry"></a>[sheet]/[page]/[system]/[part]/[measure]/[voice](#voice)/[slots](#slots)/entry
## <a name="slots-key"></a>[sheet]/[page]/[system]/[part]/[measure]/[voice](#voice)/[slots](#slots)/[entry](#slots-entry)/key
Slot ID within measure stack
## <a name="slots-value"></a>[sheet]/[page]/[system]/[part]/[measure]/[voice](#voice)/[slots](#slots)/[entry](#slots-entry)/value
this instance of [SlotVoice class] defines which chord represents the voice in given slot, and how.
### value.`chord`
Reference of chord (head-chord or rest-chord).
### value.`status`
One of:

    BEGIN    // chord begins at this slot
    CONTINUE // chord is still active at this slot
### value.`excess`
Rational value of duration excess, if any, for this voice within the measure.

## <a name="lyric-line"></a>[sheet]/[page]/[system]/[part]/lyric-line
[LyricLineInter class] is a specific sentence (with `Lyrics` role) formalized as a horizontal 
sequence of [lyric-item] inters, linked via [containment] relations.

```xml
<lyric-line number="1" font="S-41" role="Lyrics" shape="TEXT" grade="0.695" ctx-grade="0.695" staff="4" id="3336">
    <bounds x="328" y="1121" w="2045" h="38"/>
</lyric-line>
```

See description of [sentence] attributes.

### lyric-line.`number`
The (1-based) number of this line within the part lyric lines, ordered vertically.
### lyric-line.`role`
Always `Lyrics`

## <a name="slur"></a>[sheet]/[page]/[system]/[part]/slur
[SlurInter class] represents a slur (or a tie) interpretation.
```xml
<slur above="true" right-extension="3120" shape="SLUR" glyph="3021" grade="0.683" ctx-grade="0.901" id="3022">
    <bounds x="2176" y="688" w="220" h="34"/>
    <curve x1="2176" y1="721" ctrlx1="2241.6" ctrly1="677.3" ctrlx2="2329.7" ctrly2="676.7" x2="2395" y2="721"/>
</slur>
<slur above="false" tie="true" shape="SLUR" glyph="3026" grade="0.65" ctx-grade="0.924" id="3027">
    <bounds x="784" y="1082" w="234" h="18"/>
    <curve x1="784" y1="1082" ctrlx1="847" ctrly1="1104.4" ctrlx2="954.8" ctrly2="1104.9" x2="1017" y2="1082"/>
</slur>
```
### slur.`above`
Boolean telling whether the slur goes above or below the embraced heads.
### slur.`tie`
Boolean to indicate a tie, rather than a plain slur.
### slur.`left-extension`
Reference of slur (in previous system of the same page) which extends this slur.
### slur.`right-extension`
Reference of slur (in next system of the same page) which extends this slur.

## <a name="curve"></a>[sheet]/[page]/[system]/[part]/[slur](#slur)/curve
The underlying bézier curve for the slur.
### curve.`x1`
Abscissa of starting point
### curve.`y1`
Ordinate of starting point
### curve.`ctrlx1`
Abscissa of first control point
### curve.`ctrly1`
Ordinate of first control point
### curve.`ctrlx2`
Abscissa of second control point
### curve.`ctrly2`
Ordinate of second control point
### curve.`x2`
Abscissa of ending point
### curve.`y2`
Ordinate of ending point

<!-- free-glyphs -->

## <a name="free-glyphs"></a>[sheet]/[page]/[system]/free-glyphs
There is a sheet-based index of [Glyph class] instances that makes sure that two instances are not
identical (made of the same set of pixels).
That index registers each glyph instance (assigning it a unique ID within the containing sheet).

To avoid having to store and manage too many glyphs, the glyph index only keeps a *weak* reference
to any instance. 
Using a weak reference means that the (weakly-)referenced instance will get discarded by the next 
garbage collection if there is no other (strong) reference on it.

A `Glyph` instance is generally referenced by one or several `Inter` instances, but some glyphs
are not (yet? / anymore?) referenced by any inter.
If for some reason we want to keep a few of these isolated glyphs alive for a while, we have to 
explicitly reference them: this is the purpose of this `free-glyphs` collection at system level.

This element is just a list of references to some glyphs to keep, because they may be interesting
for some processing of the containing system.

<!-- sig -->

## <a name="sig"></a>[sheet]/[page]/[system]/sig
This instance of [SIGraph class] describes the *Symbol Interpretation Graph* (vertices and edges)
for the system at hand.

```xml
<sig>
    <inters>
        ...
    </inters>
    <relations>
        ...
    </relations>
</sig>
```

children:
[inters],
[relations]

## <a name="inters"></a>[sheet]/[page]/[system]/[sig]/inters
All inters provide the common [inter](#inter) attributes (`glyph`, `grade`, `ctx-grade`,
`frozen`, `staff` and `id`) and `bounds` sub-element.
There is thus no need to replicate these descriptions for each element, except where any special 
case is encountered.

## <a name="alter"></a>[sheet]/[page]/[system]/[sig]/[inters]/alter
[AlterInter class] defines an isolated alteration sign (as opposed to a key alter).

### alter.`pitch`
Vertical pitch position on the staff.
### alter.`shape`
One of:

    FLAT
    NATURAL
    SHARP
    DOUBLE_SHARP
    DOUBLE_FLAT

## <a name="arpeggiato"></a>[sheet]/[page]/[system]/[sig]/[inters]/arpeggiato
[ArpeggiatoInter class] defines the arpeggiato notation along the heads of a chord.
### arpeggiato.`shape`
Always `ARPEGGIATO`

## <a name="articulation"></a>[sheet]/[page]/[system]/[sig]/[inters]/articulation
[ArticulationInter class] defines an articulation related to a chord.

### articulation.`shape`
One of:

    ACCENT
    MARCATO
    STACCATISSIMO
    STACCATO
    TENUTO

## <a name="augmentation-dot"></a>[sheet]/[page]/[system]/[sig]/[inters]/augmentation-dot
[AugmentationDotInter class] defines a dot interpreted as an augmentation symbol linked (via an 
instance of [AugmentationRelation class]) to each potentially augmented entity: note (head or rest)
or other augmentation dot.

## <a name="barline"></a>[sheet]/[page]/[system]/[sig]/[inters]/barline
This element represents the physical barline portion ([BarlineInter class]) between top line and bottom 
line of a staff.

```xml
<barline staff-end="LEFT" width="4" shape="THIN_BARLINE" glyph="7" grade="0.8" ctx-grade="0.944" staff="1" id="8">
    <bounds x="375" y="581" w="4" h="75"/>
    <median>
        <p1 x="376.5" y="581"/>
        <p2 x="376.5" y="656"/>
    </median>
</barline>
```
children:
[median](#bar-median)

### bar.`staff-end`
Optional attribute to indicate whether this barline is a staff end.
Value is either `LEFT` or `RIGHT`.
### bar.`width`
Measured value (as a double) of barline width
### bar.`shape`
`THIN_BARLINE` or `THICK_BARLINE`

## <a name="bar-median"></a>[sheet]/[page]/[system]/[sig]/[inters]/[barline]/median
Definition of median segment ([Line2D class]) of the barline

children:
[p1](#bar-p1),
[p2](#bar-p2)

## <a name="bar-p1"></a>[sheet]/[page]/[system]/[sig]/[inters]/[barline]/[median](#bar-median)/p1
Top middle point ([Point2D class])
### p1.`x`
Abscissa (double)
### p1.`y`
Ordinate (double)

## <a name="bar-p2"></a>[sheet]/[page]/[system]/[sig]/[inters]/[barline]/[median](#bar-median)/p2
Bottom middle point ([Point2D class])
### p2.`x`
Abscissa (double)
### p2.`y`
Ordinate (double)

## <a name="bar-connector"></a>[sheet]/[page]/[system]/[sig]/[inters]/bar-connector
[BarConnectorInter class] defines a concrete connector between two physical [BarlineInter class] 
instances (see [bar](#bar).
Remember that the [BarlineInter class] refers only to the vertical segment of a (potentially very long)
vertical barline, as limited by staff height. A connector is simply the portion from one staff to
the staff below.

```xml
<bar-connector width="4" shape="THIN_CONNECTOR" grade="0.8" ctx-grade="0.8" id="85">
    <bounds x="375" y="656" w="4" h="150"/>
    <median>
        <p1 x="376.5" y="656"/>
        <p2 x="376.5" y="806"/>
    </median>
</bar-connector>
```
children:
[median](#connector-median)

Note there is of course no related `staff`.
There is no underlying `glyph` either but a rather vertical parallelogram is used instead. 

### bar-connector.`width`
Measured value (as a double) of connector width
### bar-connector.`shape`
`THIN_CONNECTOR` or `THICK_CONNECTOR`

## <a name="connector-median"></a>[sheet]/[page]/[system]/[sig]/[inters]/[bar-connector](#bar-connector)/median
Definition of rather vertical median segment ([Line2D class]) of the connector.

children:
[p1](#connector-p1),
[p2](#connector-p2)

## <a name="connector-p1"></a>[sheet]/[page]/[system]/[sig]/[inters]/[bar-connector](#bar-connector)/[median](#connector-median)/p1
Top middle point ([Point2D class])
### p1.`x`
Abscissa (double)
### p1.`y`
Ordinate (double)

## <a name="connector-p2"></a>[sheet]/[page]/[system]/[sig]/[inters]/[bar-connector](#bar-connector)/[median](#connector-median)/p2
Bottom middle point ([Point2D class])
### p2.`x`
Abscissa (double)
### p2.`y`
Ordinate (double)

## <a name="bracket"></a>[sheet]/[page]/[system]/[sig]/[inters]/bracket
[BracketInter class] defines a *portion of* a bracket which is a vertical segment, 
often rather thick, with serifs on each vertical end.

NOTA: Today, Audiveris recognizes a `Bracket` as such only if it embraces more than one staff.

```xml
<bracket kind="TOP" width="5.0" shape="BRACKET" glyph="5" grade="0.800" staff="1" id="6">
    <bounds x="392" y="318" w="5" h="51"/>
    <median>
        <p1 x="394.0" y="318.0"/>
        <p2 x="394.0" y="369.0"/>
    </median>
</bracket>
```
Same elements and attributes of [bar](#bar) except for `shape` set as `BRACKET`.
### bracket.`kind`
Based on number of serif's (for the staff portion at hand only). It's one of:  

        TOP     // Serif on top of bracket portion
        BOTH    // Serif's on both ends of bracket portion
        BOTTOM  // Serif on bottom of bracket portion
        NONE    // No serif at all (for this portion)
### bracket.`shape`
Always `BRACKET`

## <a name="bracket-connector"></a>[sheet]/[page]/[system]/[sig]/[inters]/bracket-connector
[BracketConnectorInter class] defines a concrete vertical connector between two instances of 
[BracketInter class] instances, just like a `BarConnector` between two `Barline` instances.

Same elements and attributes as [bar-connector](#bar-connector), except `shape` attribute set to 
`BRACKET_CONNECTOR`.

## <a name="beam"></a>[sheet]/[page]/[system]/[sig]/[inters]/beam
[BeamInter class] defines a beam linked to several stems (at least one on each horizontal side, plus
perhaps others in the middle). See also [beam-hook].
```xml
<beam height="9.1" shape="BEAM" grade="0.664" ctx-grade="0.964" id="1072">
    <bounds x="789" y="941" w="195" h="48"/>
    <median>
        <p1 x="789" y="983.4"/>
        <p2 x="983" y="946.5"/>
    </median>
</beam>
```
Note there is no underlying `glyph` defined for a `beam` (or `beam-hook`), the area is handled as
a parallelogram.
There is no related `staff` either, because a beam may be "shared" between two staves.
### beam.`height`
Vertical thickness (as a double) of beam.
### beam.`shape`
Always `BEAM`

## <a name="beam-median"></a>[sheet]/[page]/[system]/[sig]/[inters]/[beam](#beam)/median
Definition of (rather horizontal) median segment ([Line2D class]) of the beam.

children:
[p1](#beam-p1),
[p2](#beam-p2)

## <a name="beam-p1"></a>[sheet]/[page]/[system]/[sig]/[inters]/[beam](#beam)/[median](#beam-median)/p1
Left center point ([Point2D class])
### p1.`x`
Abscissa (double)
### p1.`y`
Ordinate (double)

## <a name="beam-p2"></a>[sheet]/[page]/[system]/[sig]/[inters]/[beam](#beam)/[median](#beam-median)/p2
Right center point ([Point2D class])
### p2.`x`
Abscissa (double)
### p2.`y`
Ordinate (double)

## <a name="beam-hook"></a>[sheet]/[page]/[system]/[sig]/[inters]/beam-hook
[BeamHookInter class] defines a (short) beam linked to a stem on only one side.

```xml
<beam-hook height="9.0" shape="BEAM_HOOK" grade="0.652" ctx-grade="0.885" id="972">
    <bounds x="1812" y="787" w="17" h="11"/>
    <median>
        <p1 x="1812.0" y="792.0"/>
        <p2 x="1828.0" y="792.0"/>
    </median>
    <chords>3274</chords>
</beam-hook>
```
Same elements and attribute as [beam](#beam), except for `shape` attribute.
Note that the `chords` element contains just the reference to a single chord.
### beam-hook.`shape`
Always `BEAM_HOOK`

## <a name="brace"></a>[sheet]/[page]/[system]/[sig]/[inters]/brace
[BraceInter class] defines a curly brace on the left side of staves, embracing 2 or more staves, to
define either a part or a group.

```xml
<brace shape="BRACE" glyph="1" grade="0.8" ctx-grade="0.8" id="2">
    <bounds x="347" y="806" w="18" h="301"/>
</brace>
```
### brace.`shape`
Always `BRACE`

## <a name="chord-name"></a>[sheet]/[page]/[system]/[sig]/[inters]/chord-name
[ChordNameInter class] defines a chord name indication, such as "F#m7", generally located above a 
staff and aligned with a head chord.

This is a subclass of more general [word](#word), refer to it for word-level attributes and elements.

NOTA: Though fully defined here in this documentation, chord names are not yet detected by Audiveris
OMR which today considers them as plain words.

children:
[root](#root),
[bass](#bass),
[degree](#degree)

### chord-name.`kind`
One of:  

    MAJOR               // the default
    MINOR                   
    AUGMENTED               
    DIMINISHED              
    DOMINANT                
    MAJOR_SEVENTH           
    MINOR_SEVENTH           
    DIMINISHED_SEVENTH      
    AUGMENTED_SEVENTH       
    HALF_DIMINISHED         
    MAJOR_MINOR             
    MAJOR_SIXTH             
    MINOR_SIXTH             
    DOMINANT_NINTH          
    MAJOR_NINTH;
    MINOR_NINTH;
    DOMINANT_11_TH;
    MAJOR_11_TH;
    MINOR_11_TH;
    DOMINANT_13_TH;
    MAJOR_13_TH;
    MINOR_13_TH;

## <a name="root"></a>[sheet]/[page]/[system]/[sig]/[inters]/[chord-name](#chord-name)/root
Root note of the chord.

### root.`step`
One of `A`, `B`, `C`, `D`, `E`, `F`, `G`

### root.`alter`
Optional alteration value: 1 for sharp, -1 for flat

## <a name="bass"></a>[sheet]/[page]/[system]/[sig]/[inters]/[chord-name](#chord-name)/bass
Bass note of the chord, if any.

### bass.`step`
One of `A`, `B`, `C`, `D`, `E`, `F`, `G`

### bass.`alter`
Optional alteration value: 1 for sharp, -1 for flat

## <a name="degree"></a>[sheet]/[page]/[system]/[sig]/[inters]/[chord-name](#chord-name)/degree
Degree information if any (there may be several elements).

### degree.`value`
nth value of the degree, with respect to the chord root.
### degree.`alter`
Optional alteration value: 1 for sharp, -1 for flat
### degree.`type`
Operation: `ADD`, `ALTER` or `SUBTRACT` 
### degree.`text`
Specific text display for degree operation, if any.

## <a name="clef"></a></a>[sheet]/[page]/[system]/[sig]/[inters]/clef
This element represents a Clef ([ClefInter class]) candidate.

```xml
  <clef kind="TREBLE" pitch="0.1" shape="G_CLEF" glyph="148" grade="0.796" frozen="true" ctx-grade="0.958" staff="1" id="149">
    <bounds x="399" y="550" w="49" h="139"/>
  </clef>
```

### clef.`kind`
`TREBLE`, `BASS`, `ALTO`, `TENOR` or `PERCUSSION`
### clef.`pitch`
Vertical pitch position on the staff.
In a 5-line staff, 0 is mid line, -4 top line, +4 bottom line
### clef.`shape`
Shape of the clef: `G_CLEF`, `G_CLEF_8VA`, `G_CLEF_8VB`, `C_CLEF`, `F_CLEF`, `F_CLEF_8VA`, 
`F_CLEF_8VB` or `PERCUSSION_CLEF`


## <a name="dynamics"></a>[sheet]/[page]/[system]/[sig]/[inters]/dynamics
[DynamicsInter class] defines a dynamics indication (forte, piano, ...)

```xml
<dynamics shape="DYNAMICS_P" glyph="3670" grade="0.799" ctx-grade="0.799" staff="4" id="3832">
    <bounds x="736" y="1395" w="38" h="33"/>
</dynamics>
```
### dynamics.`shape`
One of:

    DYNAMICS_P
    DYNAMICS_PP
    DYNAMICS_MP
    DYNAMICS_F
    DYNAMICS_FF
    DYNAMICS_MF
    DYNAMICS_FP
    DYNAMICS_SF
    DYNAMICS_SFZ

## <a name="ending"></a>[sheet]/[page]/[system]/[sig]/[inters]/ending
[EndingInter class] defines an ending indication. It is made of a horizontal segment above a staff,
with a vertical leg on the left, and an optional vertical leg on the right.

```xml
<ending shape="ENDING" grade="0.747" ctx-grade="0.747" id="3673">
    <bounds x="1469" y="1564" w="411" h="2"/>
    <left-leg>
        <p1 x="1466.9" y="1563"/>
        <p2 x="1466.8" y="1630"/>
    </left-leg>
    <line>
        <p1 x="1469" y="1564"/>
        <p2 x="1879" y="1565"/>
    </line>
    <right-leg>
        <p1 x="1881.8" y="1563"/>
        <p2 x="1882.1" y="1627"/>
    </right-leg>
</ending>
```

children:
[left-leg](#left-leg),
[line](#ending-line),
[right-leg](#right-leg)

### ending.`shape`
Always `ENDING`

## <a name="left-leg">   </a>[sheet]/[page]/[system]/[sig]/[inters]/[ending](#ending)/left-leg
Defines the vertical leg, implemented by [Line2D class] on left side of ending line.

children:
[p1](#left-leg-p1),
[p2](#left-leg-p2)

## <a name="left-leg-p1"></a>[sheet]/[page]/[system]/[sig]/[inters]/[ending](#ending)/[left-leg](#left-leg)/p1
Top point of leg ([Point2D class])
### p1.`x`
Abscissa (double)
### p1.`y`
Ordinate (double)

## <a name="left-leg-p2"></a>[sheet]/[page]/[system]/[sig]/[inters]/[ending](#ending)/[left-leg](#left-leg)/p2
Bottom point of leg ([Point2D class])
### p2.`x`
Abscissa (double)
### p2.`y`
Ordinate (double)

## <a name="ending-line"></a>[sheet]/[page]/[system]/[sig]/[inters]/[ending](#ending)/line
Defines the horizontal ending line, implemented by [Line2D class].

children:
[p1](#ending-line-p1),
[p2](#ending-line-p2)

## <a name="ending-line-p1"></a>[sheet]/[page]/[system]/[sig]/[inters]/[ending](#ending)/[line](#ending-line)/p1
Left point of ending line ([Point2D class])
### p1.`x`
Abscissa (double)
### p1.`y`
Ordinate (double)

## <a name="ending-line-p2"></a>[sheet]/[page]/[system]/[sig]/[inters]/[ending](#ending)/[line](#ending-line)/p2
Right point of ending line ([Point2D class])
### p2.`x`
Abscissa (double)
### p2.`y`
Ordinate (double)

## <a name="right-leg"></a>[sheet]/[page]/[system]/[sig]/[inters]/[ending](#ending)/right-leg
Optional element for a vertical leg on right side of ending line, similar to [left-leg](#left-leg).

## <a name="fermata-arc"></a>[sheet]/[page]/[system]/[sig]/[inters]/fermata-arc
[FermataArcInter class] defines an arc considered as part of a fermata.

## <a name="fermata-dot"></a>[sheet]/[page]/[system]/[sig]/[inters]/fermata-dot
[FermataDotInter class] defines a dot considered as part of a fermata.

## <a name="fermata"></a>[sheet]/[page]/[system]/[sig]/[inters]/fermata
[FermataInter class] defines a `fermata` sign, above or below a staff, composed of an arc and a dot.
```xml
<fermata arc="4708" dot="4747" shape="FERMATA" grade="0.949" ctx-grade="0.988" staff="11" id="4751">
    <bounds x="1973" y="2595" w="49" h="29"/>
</fermata>
```
### fermata.`arc`
ID of fermata arc.
### fermata.`dot`
ID of fermata dot.
### fermata.`shape`
Either `FERMATA` or `FERMATA_BELOW`

## <a name="fingering"></a>[sheet]/[page]/[system]/[sig]/[inters]/fingering
[FingeringInter class] gives fingering indication, typically for guitar left-hand.

## <a name="flag"></a>[sheet]/[page]/[system]/[sig]/[inters]/flag
[FlagInter class] defines a compound of one or several flags (since they are often tightly 
intermixed). 
```xml
<flag shape="FLAG_2_UP" glyph="4371" grade="0.693" frozen="true" ctx-grade="0.86" staff="3" id="4557">
    <bounds x="761" y="814" w="22" h="50"/>
</flag>
```
### flag.`shape`
One of:

    FLAG_1      // Single flag down
    FLAG_1_UP   // Single flag up
    FLAG_2      // Double flag down
    FLAG_2_UP   // Double flag up
    FLAG_3      // Triple flag down
    FLAG_3_UP   // Triple flag up
    FLAG_4      // Quadruple flag down
    FLAG_4_UP   // Quadruple flag up
    FLAG_5      // Quintuple flag down
    FLAG_5_UP   // Quintuple flag up

## <a name="fret"></a>[sheet]/[page]/[system]/[sig]/[inters]/fret
[FretInter class] gives fret number indication, typically for guitar left-hand.

<!-- head -->

## <a name="head"></a>[sheet]/[page]/[system]/[sig]/[inters]/head
An instance of [HeadInter class] (standard heads) found in staff.

```xml
<head anchor="RIGHT_STEM" pitch="-5" shape="NOTEHEAD_BLACK" glyph="1470" grade="0.603" frozen="true" ctx-grade="0.833" staff="2" id="1471">
    <bounds x="1154" y="787" w="23" h="20"/>
    <pivot x="1176" y="797"/>
</head>
```

children:
[pivot](#pivot)

### head.`anchor`
Defines the kind of anchor used for template, one of:

    CENTER            // area center
    MIDDLE_LEFT       // X at symbol left abscissa, Y at middle
    TOP_LEFT_STEM     // X at symbol left stem, Y at high stem ordinate
    LEFT_STEM         // X at symbol left stem, Y at middle
    BOTTOM_LEFT_STEM  // X at symbol left stem, Y at low stem ordinate
    TOP_RIGHT_STEM    // X at symbol right stem, Y at high stem ordinate
    RIGHT_STEM        // X at symbol right stem, Y at middle
    BOTTOM_RIGHT_STEM // X at symbol right stem, Y at low stem ordinate

### head.`mirror`
Indicates that this head inter is mirrored with another head inter.
(see [mirrored](https://github.com/Audiveris/audiveris-v5/wiki/Main-Concepts#mirrored))
### head.`pitch`
Vertical pitch position on the staff.
In a 5-line staff, 0 is mid line, -4 top line, +4 bottom line
### head.`shape`
One of:

    NOTEHEAD_BLACK
    NOTEHEAD_VOID
    WHOLE_NOTE
    NOTEHEAD_BLACK_SMALL
    NOTEHEAD_VOID_SMALL
    WHOLE_NOTE_SMALL
    BREVE               // not yet implemented

## <a name="pivot"></a>[sheet]/[page]/[system]/[sig]/[inters]/[head]/pivot
Pivot point ([Point class]) chosen for template.
### pivot.`x`
Integer abscissa of pivot
### pivot.`y`
Integer ordinate of pivot

## <a name="key"></a>[sheet]/[page]/[system]/[sig]/[inters]/key
[KeyInter class] describes a key signature.
The [key-alter](#key-alter) members of this ensemble are linked via a [containment](#containment)
relation.
```xml
<key fifths="3" grade="0.961" frozen="true" ctx-grade="0.992" staff="1" id="193">
  <bounds x="471" y="546" w="60" h="89"/>
</key>
```
### key.`fifths`
A non-zero integer value, from -7 for 7 flats to 7 for 7 sharps.

## <a name="head-chord"></a>[sheet]/[page]/[system]/[sig]/[inters]/head-chord
This instance of [HeadChordInter class] defines a chord of one or several standard head(s) which
are linked to this head-chord by a [containment] relation.
The head-chord may also have a [stem], linked via a [chord-stem] relation.

In a chord, all notes are assumed to have the same duration. Otherwise, the chord should be further
split.

## <a name="key-alter"></a>[sheet]/[page]/[system]/[sig]/[inters]/key-alter
An alteration sign ([KeyAlterInter class]), either a flat or a sharp (natural sign is not yet handled 
in a key signature).
The containing [key](#key) ensemble is linked via a [containment](#containment) relation.
```xml
<key-alter pitch="-4" shape="SHARP" glyph="173" grade="0.74" frozen="true" ctx-grade="0.96" staff="1" id="190">
  <bounds x="471" y="555" w="18" h="52"/>
</key-alter>
```
### key-alter.`pitch`
Vertical pitch position on the staff.
### key-alter.`shape`
`FLAT` or `SHARP`

## <a name="ledger"></a>[sheet]/[page]/[system]/[sig]/[inters]/ledger
One instance of ([LedgerInter class]) per ledger.
```xml
<ledger shape="LEDGER" glyph="1471" grade="0.774" ctx-grade="0.774" staff="6" id="1472">
  <bounds x="501" y="1466" w="35" h="5"></bounds>
</ledger>
```
### ledger.`shape`
Always `LEDGER`

## <a name="lyric-item"></a>[sheet]/[page]/[system]/[sig]/[inters]/lyric-item
[LyricItemInter class] defines the smallest item within a lyric line.
It is a subclass of [WordInter class].

```xml
<lyric-item kind="Syllable" syllabic="SINGLE" value="Im" font="S-42" shape="TEXT" glyph="2730" grade="0.733" ctx-grade="0.733" staff="4" id="2747">
    <bounds x="747" y="1557" w="45" h="27"/>
    <location x="747" y="1584"/>
</lyric-item>
<lyric-item kind="Syllable" syllabic="BEGIN" value="Wun" font="S-40" shape="TEXT" glyph="2734" grade="0.701" ctx-grade="0.701" staff="4" id="2748">
    <bounds x="833" y="1557" w="78" h="28"/>
    <location x="833" y="1584"/>
</lyric-item>
<lyric-item kind="Hyphen" value="-" font="41" shape="TEXT" glyph="2725" grade="0.796" ctx-grade="0.796" staff="4" id="2749">
    <bounds x="978" y="1573" w="11" h="3"/>
    <location x="978" y="1584"/>
</lyric-item>
<lyric-item kind="Syllable" syllabic="MIDDLE" value="der" font="S-42" shape="TEXT" glyph="2735" grade="0.699" ctx-grade="0.699" staff="4" id="2750">
    <bounds x="1058" y="1555" w="52" h="30"/>
    <location x="1058" y="1584"/>
</lyric-item>
<lyric-item kind="Hyphen" value="-" font="S-44" shape="TEXT" glyph="2726" grade="0.699" ctx-grade="0.699" staff="4" id="2751">
    <bounds x="1111" y="1573" w="11" h="3"/>
    <location x="1111" y="1584"/>
</lyric-item>
<lyric-item kind="Syllable" syllabic="END" value="schönen" font="S-41" shape="TEXT" glyph="2741" grade="0.699" ctx-grade="0.699" staff="4" id="2752">
    <bounds x="1125" y="1555" w="132" h="30"/>
    <location x="1125" y="1584"/>
</lyric-item>
```

See other attributes in [word](#word).

### lyric-item.`kind`
Defines whether the item is a lyric word syllable or a special indication.

One of:
        
        Elision
        Extension        
        Hyphen      // between syllables
        Syllable

### lyric-item.`syllabic`
Only for a syllable item, this defines how the syllable fits within the containing lyric word.

For example, "der" is a MIDDLE syllable in the lyric word (Wun - der - schönen).

One of:

        SINGLE  // Single-syllable word
        BEGIN   // Syllable that begins a word
        MIDDLE  // Syllable at the middle of a word
        END     // Syllable that ends a word

## <a name="marker"></a>[sheet]/[page]/[system]/[sig]/[inters]/marker
[MarkerInter class] defines a score marker.
### marker.`shape`
One of:

    CODA
    SEGNO
    DAL_SEGNO
    DA_CAPO

## <a name="ornament"></a>[sheet]/[page]/[system]/[sig]/[inters]/ornament
[OrnamentInter class] defines a chord ornament.
### ornament.`shape`
One of:

    TR
    TURN
    TURN_INVERTED
    TURN_UP
    TURN_SLASH
    MORDENT
    MORDENT_INVERTED
    GRACE_NOTE_SLASH
    GRACE_NOTE

## <a name="pedal"></a>[sheet]/[page]/[system]/[sig]/[inters]/pedal
[PedalInter class] defines a pedal (start) or pedal up (stop) event.

```xml
<pedal shape="PEDAL_MARK" glyph="3795" grade="0.787" ctx-grade="0.787" id="3796">
    <bounds x="637" y="1125" w="60" h="38"/>
</pedal>
```
### pedal.`shape`
Either `PEDAL_MARK` or `PEDAL_UP_MARK`

## <a name="plucking"></a>[sheet]/[page]/[system]/[sig]/[inters]/plucking
[PluckingInter class] defines plucking indication typically for guitar right-hand.
### plucking.`letter`
Either 'p', 'm', 'i' or 'a'.

## <a name="repeat-dot"></a>[sheet]/[page]/[system]/[sig]/[inters]/repeat-dot
[RepeatDotInter class] defines a repeat dot (related to a barline).

```xml
<repeat-dot pitch="-1" shape="REPEAT_DOT" glyph="2318" grade="0.799" ctx-grade="0.969" staff="1" id="2434">
    <bounds x="1274" y="356" w="11" h="10"/>
</repeat-dot>
<repeat-dot pitch="1" shape="REPEAT_DOT" glyph="2319" grade="0.8" ctx-grade="0.969" staff="1" id="2435">
    <bounds x="1274" y="377" w="10" h="10"/>
</repeat-dot>
```
### repeat-dot.`pitch`
-1.0 for the upper dot and +1.0 for the lower dot.
Note that the two repeat dots in a pair support each other.

<!-- rest -->

## <a name="rest"></a>[sheet]/[page]/[system]/[sig]/[inters]/rest
Defines a rest sign ([RestInter class]).
```xml
<rest pitch="0.5" shape="ONE_16TH_REST" glyph="3639" grade="0.8" frozen="true" ctx-grade="0.8" staff="1" id="3788">
    <bounds x="655" y="603" w="24" h="55"/>
</rest>
```
### rest.`pitch`
Vertical pitch position on the staff.
### rest.`shape`
One of:

    LONG_REST
    BREVE_REST
    WHOLE_REST
    HALF_REST
    QUARTER_REST
    EIGHTH_REST
    ONE_16TH_REST
    ONE_32ND_REST
    ONE_64TH_REST
    ONE_128TH_REST

## <a name="rest-chord"></a>[sheet]/[page]/[system]/[sig]/[inters]/rest-chord
This instance of [RestChordInter class] defines a chord of just one [rest] (to be consistent with 
other chords) and which is linked via a [containment] relation.

## <a name="sentence"></a>[sheet]/[page]/[system]/[sig]/[inters]/sentence
[SentenceInter class] is a horizontal sequence of words.

See more specific subclasses: [lyric-line](#lyric-line) and [chord-name](#chord-name).

```xml
<word value="DICHTERLIEBE," font="SC-58" shape="TEXT" glyph="2681" grade="0.628" ctx-grade="0.628" staff="1" id="2699">
    <bounds x="973" y="163" w="428" h="49"/>
    <location x="973" y="202"/>
</word>
<word value="Op." font="S-59" shape="TEXT" glyph="2680" grade="0.728" ctx-grade="0.728" staff="1" id="2700">
    <bounds x="1421" y="163" w="80" h="52"/>
    <location x="1421" y="202"/>
</word>
<word value="48" font="S-58" shape="TEXT" glyph="2679" grade="0.675" ctx-grade="0.675" staff="1" id="2701">
    <bounds x="1520" y="163" w="54" h="40"/>
    <location x="1520" y="203"/>
</word>
<sentence font="SC-58" role="Number" shape="TEXT" grade="0.677" ctx-grade="0.677" staff="1" id="2702">
    <bounds x="973" y="163" w="601" h="52"/>
    <words>2699 2700 2701</words>
</sentence>
```

children:
[words](#words)
### sentence.`font`
The *averaged*  font among line words. See font description in [word](#word).
### sentence.`role`
Refines the sentence role as one of:

    UnknownRole     // unknown
    Title           // title of the opus
    Direction       // playing instruction
    Number          // number for this opus
    PartName        // name for the part
    Creator         // creator (with no precise type)
    CreatorArranger // creator (arranger)
    CreatorComposer // creator (composer)
    CreatorLyricist // creator (lyricist)
    Rights          // copyright notice

Roles assigned in specific sentences subclasses:

    Lyrics          // for lyric-line
    ChordName       // for chord-name
### sentence.`shape`
Always `TEXT`

## <a name="time-pair"></a>[sheet]/[page]/[system]/[sig]/[inters]/time-pair
Element for a time signature defined as a pair ([TimePairInter class]) of numbers: numerator and denominator.
```xml
<time-pair time-rational="3/4" grade="0.798" frozen="true" ctx-grade="0.798" staff="1" id="277">
  <bounds x="444" y="796" w="26" h="68"/>
</time-pair>
```
### time-pair.`time-rational`
Time rational value, such as *3/4* or *6/8*

## <a name="time-number"></a>[sheet]/[page]/[system]/[sig]/[inters]/time-number
One element for each number ([TimeNumberInter class]) within a [time-pair] signature
which is linked via a [containment](#containment) relation.
```xml
<number side="TOP" value="3" shape="TIME_FOUR" glyph="253" grade="0.797" frozen="true" ctx-grade="0.952" staff="1" id="254">
  <bounds x="444" y="796" w="25" h="32"/>
</number>
```
```xml
<number side="BOTTOM" value="4" shape="TIME_FOUR" glyph="249" grade="0.799" frozen="true" ctx-grade="0.952" staff="1" id="257">
  <bounds x="445" y="832" w="25" h="32"/>
</number>
```
### number.`side`
`TOP` for numerator, `BOTTOM` for denominator.
### number.`value`
Integer value of the number sign.
### number.`shape`
One of:

    TIME_ONE        //  1
    TIME_TWO        //  2
    TIME_THREE      //  3
    TIME_FOUR       //  4
    TIME_FIVE       //  5
    TIME_SIX        //  6
    TIME_SEVEN      //  7
    TIME_EIGHT      //  8
    TIME_NINE       //  9
    TIME_TWELVE     // 12
    TIME_SIXTEEN    // 16


## <a name="time-whole"></a>[sheet]/[page]/[system]/[sig]/[inters]/time-whole
Element for a whole time signature ([TimeWholeInter class])
```xml
<time-whole time-rational="2/4" shape="TIME_TWO_FOUR" glyph="240" grade="0.8" frozen="true" staff="1" id="241">
  <bounds x="565" y="582" w="27" h="75"/>
</time-whole>
</header>
```
### time-whole.`time-rational`
Time rational value, such as *3/4* or *6/8*
### time-whole.`shape`
Standard shape `COMMON_TIME` or `CUT_TIME`.
Or one of predefined time combos: `TIME_FOUR_FOUR`, `TIME_TWO_TWO`, `TIME_TWO_FOUR`, 
`TIME_THREE_FOUR`, `TIME_FIVE_FOUR`, `TIME_THREE_EIGHT` or `TIME_SIX_EIGHT`.

## <a name="words">[sheet]/[page]/[system]/[sig]/[inters]/[sentence](#sentence)/words
List of references to contained [WordInter class] instances.

## <a name="word"></a>[sheet]/[page]/[system]/[sig]/[inters]/word
[WordInter class] defines a word within a [sentence](#sentence).

```xml
<word value="Voice" font="S-39" shape="TEXT" glyph="2678" grade="0.703" ctx-grade="0.703" staff="1" id="2703">
    <bounds x="235" y="605" w="92" h="29"/>
    <location x="235" y="634"/>
</word>
<sentence font="S-39" role="PartName" shape="TEXT" grade="0.703" ctx-grade="0.703" staff="1" id="2704">
    <bounds x="235" y="605" w="92" h="29"/>
    <words>2703</words>
</sentence>
```
See the description of more specific [lyric-item](#lyric-item) within a [lyric-line](#lyric-line).

children:
[location](#word-location)

### word.`value`
The UTF-8 string value of the word.
### word.`font`
Font information, formatted as: "\[`attributes`-\]`size`"

`attributes` field can be any subset of:

    B   (Bold)
    I   (Italic)
    U   (Underlined)
    M   (Monospace)
    S   (Serif)
    C   (Smallcaps)

`size` field is the font point size.

The field separator ("-") , between `attributes` and `size` fields, is present only if the 
`attributes` field is not empty.

### word.`shape`
Always `TEXT`

## <a name="word-location"></a>[sheet]/[page]/[system]/[sig]/[inters]/[word](#word)/location
Location of word start within sheet.
### location.`x`
Integer abscissa of word
### location.`y`
Integer *baseline* ordinate of word

## <a name="small-beam"></a>[sheet]/[page]/[system]/[sig]/[inters]/small-beam
[SmallBeamInter class] is a cue beam. Same description as [beam](#beam) but with a `SMALL_BEAM` shape.

## <a name="small-chord"></a>[sheet]/[page]/[system]/[sig]/[inters]/small-chord
This instance of [SmallChordInter class] defines a chord of one or several cue heads.

children:
[notes](#small-chord-notes),
[beams](#small-chord-beams)

### small-chord.`stem`
Reference of chord stem, if any.

## <a name="small-chord-notes"></a>[sheet]/[page]/[system]/[sig]/[inters]/[small-chord](#small-chord)/notes
List of references of cue heads in the chord.

## <a name="small-chord-beams"></a>[sheet]/[page]/[system]/[sig]/[inters]/[small-chord](#small-chord)/beams
List of references of small beams this chord is linked to.

## <a name="small-flag"></a>[sheet]/[page]/[system]/[sig]/[inters]/small-flag
[SmallFlagInter class] is a  cue [flag](#flag).

## <a name="stem"></a>[sheet]/[page]/[system]/[sig]/[inters]/stem
[StemInter class] defines a vertical segment as a stem.

Note there is no `staff` attribute for a stem, because it may embrace two staves.

```xml
<stem shape="STEM" glyph="469" grade="0.788" ctx-grade="0.934" id="2389">
    <bounds x="677" y="766" w="2" h="70"/>
    <top x="677.5" y="766"/>
    <bottom x="677.5" y="835"/>
</stem>
```

## <a name="stem-top"></a>[sheet]/[page]/[system]/[sig]/[inters]/[stem](#stem)/top
Top point ([Point2D class])
### top.`x`
Abscissa (double)
### top.`y`
Ordinate (double)
## <a name="stem-bottom"></a>[sheet]/[page]/[system]/[sig]/[inters]/[stem](#stem)/bottom
Bottom point ([Point2D class])
### bottom.`x`
Abscissa (double)
### bottom.`y`
Ordinate (double)

## <a name="tuplet"></a>[sheet]/[page]/[system]/[sig]/[inters]/tuplet
[TupletInter class] represents a tuplet sign (3 or 6).
Embraced chords are linked via [ChordTupletRelation class] instances.
### tuplet.`shape`
One of:

    TUPLET_THREE    // 3
    TUPLET_SIX      // 6

## <a name="wedge"></a>[sheet]/[page]/[system]/[sig]/[inters]/wedge
[WedgeInter class] defines a hairpin-shaped dynamic sign.
```xml
<wedge shape="CRESCENDO" grade="0.779" ctx-grade="0.779" id="3960">
    <bounds x="981" y="2322" w="295" h="30"/>
    <l1>
        <p1 x="981.0" y="2337.0"/>
        <p2 x="1275.0" y="2322.0"/>
    </l1>
    <l2>
        <p1 x="981.0" y="2337.0"/>
        <p2 x="1275.0" y="2350.0"/>
    </l2>
</wedge>
```
children:
[l1](#l1),
[l2](#l2)
## wedge.`shape`
Either `CRESCENDO` or `DIMINUENDO`

## <a name="wedge-l1"></a>[sheet]/[page]/[system]/[sig]/[inters]/[wedge]/l1
Definition of wedge upper line 
## <a name="wedge-l2"></a>[sheet]/[page]/[system]/[sig]/[inters]/[wedge]/l2
Definition of wedge lower line

<!-- relations -->

## <a name="relations"></a>[sheet]/[page]/[system]/[sig]/relations
This is a wrapper for all relations in system SIG.

## <a name="relation"></a>[sheet]/[page]/[system]/[sig]/[relations]/relation
Defines a (directed) edge in SIG graph.

Any `relation` contains an instance of a subclass of [Relation class] which further defines the 
type of relation.

Support relations add quality information (via a `grade` attribute, which is implicit in the 
definitions below).

children: 
[alter-head],
[augmentation],
[bar-connection],
[bar-group],
[beam-head],
[beam-stem],
[chord-arpeggiato],
[chord-articulation],
[chord-dynamics],
[chord-name](#chord-name-relation),
[chord-pedal],
[chord-sentence],
[chord-syllable],
[chord-tuplet],
[chord-wedge],
[clef-key],
[dot-fermata],
[double-dot],
[ending-bar],
[ending-sentence],
[exclusion],
[fermata-bar],
[fermata-chord],
[fermata-note],
[flag-stem],
[head-head],
[head-stem],
[key-alters],
[marker-bar],
[no-exclusion],
[repeat-dot-bar],
[repeat-dot-pair],
[slur-head],
[stem-alignment],
[time-top-bottom]

### relation.`source`
Reference of source `Inter` instance.
### relation.`target`
Reference of target `Inter` instance.

## <a name="alter-head"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/alter-head
Support [AlterHeadRelation class] between an accidental alteration (sharp, flat, natural, 
double-sharp, double-flat) and a note head.

## <a name="augmentation"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/augmentation
Support [AugmentationRelation class] between an augmentation dot and the related note (head or rest)
instance

## <a name="bar-connection"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/bar-connection
Support [BarConnectionRelation class] between the source barline (in top staff) and the target 
barline (in bottom staff) that indicates a connection (via a concrete connector).

## <a name="bar-group"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/bar-group
Link [BarGroupRelation class] between two consecutive barlines in a bar group.

## <a name="beam-head"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/beam-head
Support [BeamHeadRelation class] between beams and heads of similar sizes: standard beams with 
standard heads and small beams with small heads.

## <a name="beam-stem"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/beam-stem
Support [BeamStemRelation class] based on connection between a `beam` inter and a `stem` inter.
### beam-stem.`beam-portion`
Tells whether the stem is on `LEFT`, `CENTER` or `RIGHT` portion of the beam.
## <a name="beam-extension-point"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/[beam-stem]/extension-point
Defines the beam point ([Point2D class]) with maximum extension along the logical stem.
### extension-point.`x`
Abscissa (as a double) of extension point
### extension-point.`y`
Ordinate (as a double) of extension point

## <a name="chord-arpeggiato"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/chord-arpeggiato
Support [ChordArpeggiatoRelation class] between a (head) chord and an arpeggiato element.

## <a name="chord-articulation"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/chord-articulation
Support [ChordArticulationRelation class] between a chord and an articulation element.

## <a name="chord-dynamics"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/chord-dynamics
Support [ChordDynamicsRelation class] between a chord and a dynamics element.

## <a name="chord-name-relation"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/chord-name
Support [ChordNameRelation class] between a chord and an ornament.

## <a name="chord-ornament"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/chord-ornament
Support [ChordOrnamentRelation class] between a chord and a pedal item (either start or stop).

## <a name="chord-pedal"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/chord-pedal
Support [ChordPedalRelation class] between a chord and a pedal item (either start or stop).

## <a name="chord-sentence"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/chord-sentence
Support [ChordSentenceRelation class] between a chord and a sentence (direction).

## <a name="chord-syllable"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/chord-syllable
Support [ChordSyllableRelation class] between a chord and a lyric item (syllable).

## <a name="chord-tuplet"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/chord-tuplet
Support [ChordTupletRelation class] between a chord and a tuplet sign.

## <a name="chord-wedge"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/chord-wedge
Support [ChordWedgeRelation class] between a chord and a wedge (crescendo or diminuendo).
### chord-wedge.`side`
Tells which side of the wedge is considered: `LEFT` or `RIGHT`.

## <a name="clef-key"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/clef-key
In a staff header, a `Clef` followed by a compatible `Key` signature support each other via an
instance of [ClefKeyRelation class].

## <a name="containment"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/containment
An ensemble and its members are linked via an instance of [Containment class].

## <a name="dot-fermata"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/dot-fermata
Support [DotFermataRelation class] between a fermata dot and a fermata arc.

## <a name="double-dot"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/double-dot
Support [DoubleDotRelation class] between a second augmentation dot and a first augmentation dot 
(case of double dot augmentation).

## <a name="ending-bar"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/ending-bar
Support [EndingBarRelation class] between an ending side and a barline.

## <a name="ending-sentence"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/ending-sentence
Support [EndingSentenceRelation class] between an ending and its related text (such as "1." or "1,2").

## <a name="exclusion"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/exclusion
[Exclusion class] is a negative relation that indicates exclusion between two possible interpretations.
### exclusion.`cause`
One of:

    OVERLAP      // physical overlap
    INCOMPATIBLE // some logical incompatibility

## <a name="fermata-bar"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/fermata-bar
Support [FermataBarRelation class] between a fermata and a barline.

## <a name="fermata-chord"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/fermata-chord
Support [FermataChordRelation class] between a fermata and a chord.

## <a name="fermata-note"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/fermata-note
Support [FermataNoteRelation class] between a fermata and a chord note member.

## <a name="flag-stem"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/flag-stem
Support [FlagStemRelation class] based on connection between a `flag` inter and a `stem` inter.

## <a name="flag-extension-point"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/[flag-stem]/extension-point
Defines the flag point ([Point2D class]) with maximum extension along the logical stem.
Used to dynamically tell the kind of connection ([StemPortion class]):
`STEM_TOP`, `STEM_MIDDLE` or `STEM_BOTTOM`.

### extension-point.`x`
Abscissa (as a double) of extension point
### extension-point.`y`
Ordinate (as a double) of extension point

## <a name="head-head"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/head-head
Support [HeadHeadRelation class] between two `head` inters of the same kind (black, void, small) 
on a common `stem` inter.

## <a name="head-stem"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/head-stem
Support [HeadStemRelation class] based on connection between a note `head` inter and a `stem` inter.
### head-stem.`head-side`
Tells whether the stem is on `LEFT` or `RIGHT` side of the head.
## <a name="head-extension-point"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/[head-stem]/extension-point
Defines not the connection point but the point ([Point2D class]) with maximum extension along the 
logical stem (this allows to determine the precise stem portion of the connection).
### extension-point.`x`
Abscissa (as a double) of extension point
### extension-point.`y`
Ordinate (as a double) of extension point

## <a name="key-alters"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/key-alters
All alter signs within a `Key` signature support each other via [KeyAltersRelation class].

## <a name="marker-bar"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/marker-bar
A [MarkerBarRelation class] represents a relation between a [marker] and a [bar].

## <a name="no-exclusion"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/no-exclusion
Dummy support [NoExclusion class] to indicate that the source and target interpretations do not 
exclude one another.

## <a name="repeat-dot-bar"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/repeat-dot-bar
Support [RepeatDotBarRelation class] between a repeat dot and the related bar line.

## <a name="repeat-dot-pair"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/repeat-dot-pair
Support [RepeatDotPairRelation class] between two repeat dots in a vertical pair.

## <a name="slur-head"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/slur-head
Support [SlurHeadRelation class] between a slur and one of the two embraced note heads.
### slur-head.`side`
Tells which side of the slur is considered: `LEFT` or `RIGHT`.

## <a name="stem-alignment"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/stem-alignment
Support [StemAlignmentRelation class] telling that two stems are strongly aligned with each other 
(because they both derive from a larger root stem) and that they share the same time slot.

## <a name="time-top-bottom"></a>[sheet]/[page]/[system]/[sig]/[relations]/[relation]/time-top-bottom
Support [TimeTopBottomRelation class] between a top number and a bottom number in a time signature.


<!-- glyph-index -->

## <a name="glyph-index"></a>[sheet]/glyph-index

This is the list of definitions of [Glyph class] instances *currently* handled in the sheet, 
ordered by ID.

Remember that internally the index deals with *weak* references to glyphs, that may be 
garbage-collected if they are not referenced from some other entity.
So, from one step to another, new glyphs may enter the collection and others may get discarded.

Here below is an excerpt of a glyph index, with a vertical instance (a stem actually) and a 
horizontal instance (a staff line).

```xml
<glyph-index>
    ...
    <glyph left="683" top="582" id="39">
        <run-table orientation="VERTICAL" width="3" height="80">
            <runs>0 5 75</runs>
            <runs>0 4 76</runs>
            <runs>79</runs>
        </run-table>
    </glyph>
    ...
    <glyph left="200" top="323" groups="STAFF_LINE" id="175">
        <run-table orientation="HORIZONTAL" width="2114" height="16">
            <runs>0 1 20 1 2 7 1</runs>
            <runs>0 1 25 5 6 13 38 2 11 7 14 2 7 2 3 3 1 1 1 2 5 6 3</runs>
            <runs>0 1 25 5 6 13 38 2 11 7 158 13 25 1 5 6 1 1 1 3 2 9 2 7 1 2 1 12 1</runs>
            <runs>0 1 25 5 6 13 38 2 11 7 158 13 97 15 51 1 3 1 11 1 4 3 7 3 2 8 1</runs>
            <runs>0 90 11 7 6 12 1 9 3 1 5 5 8 2 15 1 3 2 85 13 97 15 102 15 76 1 8 2 5 1 1 1 1 5 2 4 1 7 1</runs>
            <runs>0 90 3 6 2 178 2 3 1 20 1 6 1 1 3 2 2 6 13 4 32 15 102 15 96 4 131 25 18 4 11 2 3 1 2 4 2 3 4 1 1 1 1 11 2 49 1</runs>
            <runs>0 487 1 1 4 15 20 1 75 4 131 25 94 26 86 26 10 3 6 5 1 11 2 9 1 23 1</runs>
            <runs>0 603 1 4 3 14 1 21 4 3 13 9 2 1 2 1 57 25 94 26 86 26 94 4 7 13 5 5 64 2 3 52 1</runs>
            <runs>0 608 1 200 1 6 1 1 1 3 3 2 5 6 1 6 2 3 8 26 86 26 94 4 7 13 5 5 139 13 99 2 4 2 2 1 5 3 1 1 2 13 1</runs>
            <runs>0 969 1 30 4 2 4 1 79 4 7 13 5 5 139 13 115 3 111 3 58 2 7 1 4 1 17 2 2 4 3 4 1 7 1</runs>
            <runs>0 1100 1 13 2 28 1 49 8 1 2 1 4 4 4 2 8 1 2 1 1 2 28 13 13 1 101 3 111 3 94 4 125 26 20 1 3 3 3 11 4 12 1 173 1</runs>
            <runs>0 1355 1 11 4 2 1 1 5 6 2 2 1 3 4 1 1 1 3 1 4 1 4 2 3 2 6 1 11 2 64 3 94 4 125 26 119 4 104 1 4 3 15 3 14 1 7 1 15 3 9 1 3 6 4 1 10 1 3 1 4 2 1 10 1 1 1</runs>
            <runs>0 1566 1 4 1 5 1 3 1 4 2 1 1 1 1 1 1 4 4 4 2 1 27 1 5 1 88 26 119 4 109 3 109 4 5</runs>
            <runs>0 1784 3 1 1 5 1 3 1 3 4 4 9 1 3 2 1 1 1 3 1 3 18 1 22 4 109 3 109 4 5</runs>
            <runs>0 1967 1 13 2 1 1 1 3 3 4 8 1 5 2 7 2 1 1 1 2 1 17 1 56 4 5</runs>
            <runs>0 2109 1</runs>
        </run-table>
    </glyph>
    ...
</glyph-index>
```

children:
[glyph]

## <a name="glyph"></a>[sheet]/[glyph-index]/glyph
A [Glyph class] instance represents a set of black pixels, precisely located in the containing image.

### glyph.`left`
Integer abscissa offset in containing image
### glyph.`top`
Integer ordinate offset in containing image
### glyph.`groups`
Optional list of groups this glyph instance is assigned to.
Note this is not a shape, it's only a tag sometimes used internally to handle a collection of 
symbols as a whole.

Value can be any subset of:

    STAFF_LINE
    BEAM_SPOT
    HEAD_SPOT
    VERTICAL_SEED
    LEDGER
    LEDGER_CANDIDATE
    WEAK_PART
    SYMBOL
    TIME_PART
    ALTER_PART
    DROP
 
### glyph.`id`
The glyph ID within the sheet (same ID scope as Inter instances in the same sheet).

children:
[run-table]

## <a name="run-table"></a>[sheet]/[glyph-index]/[glyph]/run-table
This [RunTable class] describes the locations of glyph pixels, relative to glyph top left location.

The run-table orientation is rather meaningless for a glyph.
For storage size reason, we use a vertical table if the glyph is more high than wide, and a 
horizontal table otherwise.

See the general description of a run-table in [BINARY.xml](https://github.com/Audiveris/audiveris-v5/wiki/binary-xml).

___

<!-- links -->

[alter]:                #alter
[alter-head]:           #alter-head
[arpeggiato]:           #arpeggiato
[articulation]:         #articulation
[augmentation]:         #augmentation
[augmentation-dot]:     #augmentation-dot
[augmentation-dots]:    #augmentation-dots
[barline]:              #barline
[barlines]:             #barlines
[bar-connection]:       #bar-connection
[bar-connector]:        #bar-connector
[bar-group]:            #bar-group
[bass]:                 #bass
[beam@scale]:           #scale-beam
[beam]:                 #beam
[beam-group]:           #beam-group
[beam-head]:            #beam-head
[beam-hook]:            #beam-hook
[beams@head-chord]:     #head-chord-beams
[beams@small-chord]:    #small-chord-beams
[beams]:                #beams
[beam-stem]:            #beam-stem
[bottom]:               #bottom
[bounds]:               #bounds
[brace]:                #brace
[bracket]:              #bracket
[bracket-connector]:    #bracket-connector
[breath-mark]:          #breath-mark
[caesura]:              #caesura
[chord-arpeggiato]:     #chord-arpeggiato
[chord-articulation]:   #chord-articulation
[chord-dynamics]:       #chord-dynamics
[chord-ornament]:       #chord-ornament
[chord-name]:           #chord-name
[chord-name-relation]:  #chord-name-relation
[chord-pedal]:          #chord-pedal
[chord-sentence]:       #chord-sentence
[chord-stem]:           #chord-stem
[chord-syllable]:       #chord-syllable
[chord-tuplet]:         #chord-tuplet
[chord-wedge]:          #chord-wedge
[chords@beam]:          #beam-chords
[chords@hook]:          #hook-chords
[clef]:                 #clef
[clefs]:                #clefs
[clef@header]:          #header-clef
[clef-key]:             #clef-key
[containment]:          #containment
[curve]:                #curve
[degree]:               #degree
[dot-fermata]:          #dot-fermata
[double-dot]:           #double-dot
[dynamics]:             #dynamics
[ending]:               #ending
[ending-bar]:           #ending-bar
[ending-sentence]:      #ending-sentence
[entry@slots]:          #slots-entry
[entry@tables]:         #tables-entry
[exclusion]:            #exclusion
[extension-point@beam]: #beam-extension-point
[extension-point@flag]: #flag-extension-point
[extension-point@head]: #head-extension-point
[fermata]:              #fermata
[fermata-arc]:          #fermata-arc
[fermata-bar]:          #fermata-bar
[fermata-chord]:        #fermata-chord
[fermata-dot]:          #fermata-dot
[fermata-note]:         #fermata-note
[fingering]:            #fingering
[flag]:                 #flag
[flags]:                #flags
[flag-stem]:            #flag-stem
[free-glyphs]:          #free-glyphs
[fret]:                 #fret
[glyph]:                #glyph
[glyph-index]:          #glyph-index
[head]:                 #head
[head-chord]:           #head-chord
[head-chords]:          #head-chords
[head-head]:            #head-head
[head-stem]:            #head-stem
[header]:               #header
[header-clef]:          #header-clef
[header-key]:           #header-key
[header-time]:          #header-time
[inter]:                #inter
[inters]:               #inters
[interline]:            #interline
[key@slots]:            #slots-key
[key@tables]:           #tables-key
[key]:                  #key
[keys]:                 #keys
[key@header]:           #header-key
[key-alter]:            #key-alter
[key-alters]:           #key-alters
[l1]:                   #wedge-l1
[l2]:                   #wedge-l2
[ledger]:               #ledger
[ledgers]:              #ledgers
[ledgers-entry]:        #ledgers-entry
[left-barline@measure]: #measure-left-barline
[left-barline@part]:    #part-left-barline
[left-leg]:             #left-leg
[line@ending]:          #ending-line
[line@scale]:           #scale-line
[line@lines]:           #lines-line
[lines]:                #lines
[location]:             #word-location
[logical-part]:         #logical-part
[lyric-item]:           #lyric-item
[lyric-line]:           #lyric-line
[lyric-lines]:          #lyric-lines
[marker]:               #marker
[marker-bar]:           #marker-bar
[measure]:              #measure
[median@bar]:           #bar-median
[median@connector]:     #connector-median
[median@beam]:          #beam-median
[mid-barline]:          #measure-mid-barline
[no-exclusion]:         #no-exclusion
[notes]:                #notes
[notes@head-chord]:     #head-chord-notes
[notes@rest-chord]:     #rest-chord-notes
[notes@small-chord]:    #small-chord-notes
[ornament]:             #ornament
[p1@bar]:               #bar-p1
[p1@connector]:         #connector-p1
[p1@beam]:              #beam-p1
[p1@ending-line]:       #ending-line-p1
[p1@left-leg]:          #left-leg-p1
[p2@bar]:               #bar-p2
[p2@connector]:         #connector-p2
[p2@beam]:              #beam-p2
[p2@ending-line]:       #ending-line-p2
[p2@left-leg]:          #left-leg-p2
[page]:                 #page
[part]:                 #part
[part-group]:           #part-group
[pedal]:                #pedal
[picture]:              #picture
[pivot]:                #pivot
[plucking]:             #plucking
[point]:                #point
[relation]:             #relation
[relations]:            #relations
[repeat-dot]:           #repeat-dot
[repeat-dot-bar]:       #repeat-dot-bar
[repeat-dot-pair]:      #repeat-dot-pair
[rest]:                 #rest
[rest-chord]:           #rest-chord
[rest-chords]:          #rest-chords
[right-barline]:        #measure-right-barline
[right-leg]:            #right-leg
[root]:                 #root
[run-table]:            #run-table
[scale]:                #scale
[sentence]:             #sentence
[sheet]:                #sheet
[sig]:                  #sig
[skew]:                 #skew
[slot]:                 #slot
[slots]:                #slots
[slur]:                 #slur
[slur-head]:            #slur-head
[slurs]:                #slurs
[small-beam]:           #small-beam
[small-chord]:          #small-chord
[small-flag]:           #small-flag
[small-interline]:      #small-interline
[stack]:                #stack
[staff]:                #staff
[staff-barline]:        #staff-barline
[stem@scale]:           #scale-stem
[stem]:                 #stem
[stem-alignment]:       #stem-alignment
[system]:               #system
[tables]:               #tables
[times]:                #times
[time@header]:          #header-time
[time-number]:          #time-number
[time-pair]:            #time-pair
[time-top-bottom]:      #time-top-bottom
[time-whole]:           #time-whole
[top]:                  #stem-top
[tuplets]:              #tuplets
[tuplet@measure]:       #measure-tuplet
[value@slots]:          #slots-value
[value@tables]:         #tables-value
[voice]:                #voice
[wedge]:                #wedge
[word]:                 #word
[words]:                #words


<!-- External references to javadoc items within Java classes -->

[Line2D class]:           [JDK/java/awt/geom/Line2D.java
[Point class]:            [JDK/java/awt/Point.java
[Point2D class]:          [JDK/java/awt/geom/Point2D.java

<!-- External references to javadoc items within Audiveris classes-->

<!-- Non-inter entities -->
[BeamGroup class]:                  ../blob/master/src/main/org/audiveris/omr/sheet/beam/BeamGroup.java
[BeamScale class]:                  ../blob/master/src/main/org/audiveris/omr/sheet/Scale.java#BeamScale
[Glyph class]:                      ../blob/master/src/main/org/audiveris/omr/glyph/Glyph.java
[InterlineScale class]:             ../blob/master/src/main/org/audiveris/omr/sheet/Scale.java#InterlineScale
[LineScale class]:                  ../blob/master/src/main/org/audiveris/omr/sheet/Scale.java#LineScale
[LogicalPart class]:                ../blob/master/src/main/org/audiveris/omr/score/LogicalPart.java
[Measure class]:                    ../blob/master/src/main/org/audiveris/omr/sheet/rhythm/Measure.java
[MeasureStack class]:               ../blob/master/src/main/org/audiveris/omr/sheet/rhythm/MeasureStack.java
[Page class]:                       ../blob/master/src/main/org/audiveris/omr/score/Page.java
[Part class]:                       ../blob/master/src/main/org/audiveris/omr/sheet/Part.java
[PartBarline class]:                ../blob/master/src/main/org/audiveris/omr/sheet/PartBarline.java
[Picture class]:                    ../blob/master/src/main/org/audiveris/omr/sheet/Picture.java
[RunTable class]:                   ../blob/master/src/main/org/audiveris/omr/run/RunTable.java
[Scale class]:                      ../blob/master/src/main/org/audiveris/omr/sheet/Scale.java
[Sheet class]:                      ../blob/master/src/main/org/audiveris/omr/sheet/Sheet.java
[Skew class]:                       ../blob/master/src/main/org/audiveris/omr/sheet/Skew.java
[SIGraph class]:                    ../blob/master/src/main/org/audiveris/omr/sig/SIGraph.java
[Slot class]:                       ../blob/master/src/main/org/audiveris/omr/sheet/rhythm/Slot.java
[SlotVoice class]:                  ../blob/master/src/main/org/audiveris/omr/sheet/rhythm/Voice.java#SlotVoice
[Staff class]:                      ../blob/master/src/main/org/audiveris/omr/sheet/Staff.java
[StaffBarline class]:               ../blob/master/src/main/org/audiveris/omr/sheet/StaffBarline.java
[StaffHeader class]:                ../blob/master/src/main/org/audiveris/omr/sheet/header/StaffHeader.java
[StaffLine class]:                  ../blob/master/src/main/org/audiveris/omr/sheet/StaffLine.java
[StemScale class]:                  ../blob/master/src/main/org/audiveris/omr/sheet/Scale.java#StemScale
[SystemInfo class]:                 ../blob/master/src/main/org/audiveris/omr/sheet/SystemInfo.java
[Voice class]:                      ../blob/master/src/main/org/audiveris/omr/sheet/rhythm/Voice.java

<!-- Inter entities -->
[AbstractBeamInter class]:          ../blob/master/src/main/org/audiveris/omr/sig/inter/AbstractBeamInter.java
[AlterInter class]:                 ../blob/master/src/main/org/audiveris/omr/sig/inter/AlterInter.java
[ArpeggiatoInter class]:            ../blob/master/src/main/org/audiveris/omr/sig/inter/ArpeggiatoInter.java
[ArticulationInter class]:          ../blob/master/src/main/org/audiveris/omr/sig/inter/ArticulationInter.java
[AugmentationDotInter class]:       ../blob/master/src/main/org/audiveris/omr/sig/inter/AugmentationDotInter.java
[BarConnectorInter class]:          ../blob/master/src/main/org/audiveris/omr/sig/inter/BarConnectorInter.java
[BarlineInter class]:               ../blob/master/src/main/org/audiveris/omr/sig/inter/BarlineInter.java
[BeamHookInter class]:              ../blob/master/src/main/org/audiveris/omr/sig/inter/BeamHookInter.java
[BeamInter class]:                  ../blob/master/src/main/org/audiveris/omr/sig/inter/BeamInter.java
[BraceInter class]:                 ../blob/master/src/main/org/audiveris/omr/sig/inter/BraceInter.java
[BracketConnectorInter class]:      ../blob/master/src/main/org/audiveris/omr/sig/inter/BracketConnectorInter.java
[BracketInter class]:               ../blob/master/src/main/org/audiveris/omr/sig/inter/BracketInter.java
[ChordNameInter class]:             ../blob/master/src/main/org/audiveris/omr/sig/inter/ChordNameInter.java
[ClefInter class]:                  ../blob/master/src/main/org/audiveris/omr/sig/inter/ClefInter.java
[DynamicsInter class]:              ../blob/master/src/main/org/audiveris/omr/sig/inter/DynamicsInter.java
[EndingInter class]:                ../blob/master/src/main/org/audiveris/omr/sig/inter/EndingInter.java
[FermataArcInter class]:            ../blob/master/src/main/org/audiveris/omr/sig/inter/FermataArcInter.java
[FermataDotInter class]:            ../blob/master/src/main/org/audiveris/omr/sig/inter/FermataDotInter.java
[FermataInter class]:               ../blob/master/src/main/org/audiveris/omr/sig/inter/FermataInter.java
[FingeringInter class]:             ../blob/master/src/main/org/audiveris/omr/sig/inter/FingeringInter.java
[FlagInter class]:                  ../blob/master/src/main/org/audiveris/omr/sig/inter/FlagInter.java
[FretInter class]:                  ../blob/master/src/main/org/audiveris/omr/sig/inter/FretInter.java
[HeadChordInter class]:             ../blob/master/src/main/org/audiveris/omr/sig/inter/HeadChordInter.java
[HeadInter class]:                  ../blob/master/src/main/org/audiveris/omr/sig/inter/HeadInter.java
[Inter class]:                      ../blob/master/src/main/org/audiveris/omr/sig/inter/Inter.java
[KeyAlterInter class]:              ../blob/master/src/main/org/audiveris/omr/sig/inter/KeyAlterInter.java
[KeyInter class]:                   ../blob/master/src/main/org/audiveris/omr/sig/inter/KeyInter.java
[LedgerInter class]:                ../blob/master/src/main/org/audiveris/omr/sig/inter/LedgerInter.java
[LyricItemInter class]:             ../blob/master/src/main/org/audiveris/omr/sig/inter/LyricItemInter.java
[LyricLineInter class]:             ../blob/master/src/main/org/audiveris/omr/sig/inter/LyricLineInter.java
[MarkerInter class]:                ../blob/master/src/main/org/audiveris/omr/sig/inter/MarkerInter.java
[OrnamentInter class]:              ../blob/master/src/main/org/audiveris/omr/sig/inter/OrnamentInter.java
[PedalInter class]:                 ../blob/master/src/main/org/audiveris/omr/sig/inter/PedalInter.java
[PluckingInter class]:              ../blob/master/src/main/org/audiveris/omr/sig/inter/PluckingInter.java
[RepeatDotInter class]:             ../blob/master/src/main/org/audiveris/omr/sig/inter/RepeatDotInter.java
[RestChordInter class]:             ../blob/master/src/main/org/audiveris/omr/sig/inter/RestChordInter.java
[RestInter class]:                  ../blob/master/src/main/org/audiveris/omr/sig/inter/RestInter.java
[SentenceInter class]:              ../blob/master/src/main/org/audiveris/omr/sig/inter/SentenceInter.java
[SlurInter class]:                  ../blob/master/src/main/org/audiveris/omr/sig/inter/SlurInter.java
[SmallBeamInter class]:             ../blob/master/src/main/org/audiveris/omr/sig/inter/SmallBeamInter.java
[SmallChordInter class]:            ../blob/master/src/main/org/audiveris/omr/sig/inter/SmallChordInter.java
[SmallFlagInter class]:             ../blob/master/src/main/org/audiveris/omr/sig/inter/SmallFlagInter.java
[StemInter class]:                  ../blob/master/src/main/org/audiveris/omr/sig/inter/StemInter.java
[TimeNumberInter class]:            ../blob/master/src/main/org/audiveris/omr/sig/inter/TimeNumberInter.java
[TimePairInter class]:              ../blob/master/src/main/org/audiveris/omr/sig/inter/TimePairInter.java
[TimeWholeInter class]:             ../blob/master/src/main/org/audiveris/omr/sig/inter/TimeWholeInter.java
[TupletInter class]:                ../blob/master/src/main/org/audiveris/omr/sig/inter/TupletInter.java
[WedgeInter class]:                 ../blob/master/src/main/org/audiveris/omr/sig/inter/WedgeInter.java
[WordInter class]:                  ../blob/master/src/main/org/audiveris/omr/sig/inter/WordInter.java

<!-- Relation entities -->
[AlterHeadRelation class]:          ../blob/master/src/main/org/audiveris/omr/sig/relation/AlterHeadRelation.java
[AugmentationRelation class]:       ../blob/master/src/main/org/audiveris/omr/sig/relation/AugmentationRelation.java
[BarConnectionRelation class]:      ../blob/master/src/main/org/audiveris/omr/sig/relation/BarConnectionRelation.java
[BarGroupRelation class]:           ../blob/master/src/main/org/audiveris/omr/sig/relation/BarGroupRelation.java
[BasicExclusion class]:             ../blob/master/src/main/org/audiveris/omr/sig/relation/BasicExclusion.java
[BeamHeadRelation class]:           ../blob/master/src/main/org/audiveris/omr/sig/relation/BeamHeadRelation.java
[BeamPortion class]:                ../blob/master/src/main/org/audiveris/omr/sig/relation/BeamPortion.java
[BeamStemRelation class]:           ../blob/master/src/main/org/audiveris/omr/sig/relation/BeamStemRelation.java
[ChordArpeggiatoRelation class]:    ../blob/master/src/main/org/audiveris/omr/sig/relation/ChordArpeggiatoRelation.java
[ChordArticulationRelation class]:  ../blob/master/src/main/org/audiveris/omr/sig/relation/ChordArticulationRelation.java
[ChordDynamicsRelation class]:      ../blob/master/src/main/org/audiveris/omr/sig/relation/ChordDynamicsRelation.java
[ChordNameRelation class]:          ../blob/master/src/main/org/audiveris/omr/sig/relation/ChordNameRelation.java
[ChordOrnamentRelation class]:      ../blob/master/src/main/org/audiveris/omr/sig/relation/ChordOrnamentRelation.java
[ChordPedalRelation class]:         ../blob/master/src/main/org/audiveris/omr/sig/relation/ChordPedalRelation.java
[ChordSentenceRelation class]:      ../blob/master/src/main/org/audiveris/omr/sig/relation/ChordSentenceRelation.java
[ChordSyllableRelation class]:      ../blob/master/src/main/org/audiveris/omr/sig/relation/ChordSyllableRelation.java
[ChordTupletRelation class]:        ../blob/master/src/main/org/audiveris/omr/sig/relation/ChordTupletRelation.java
[ChordWedgeRelation class]:         ../blob/master/src/main/org/audiveris/omr/sig/relation/ChordWedgeRelation.java
[ClefKeyRelation class]:            ../blob/master/src/main/org/audiveris/omr/sig/relation/ClefKeyRelation.java
[Containment class]:                ../blob/master/src/main/org/audiveris/omr/sig/relation/Containment.java
[CrossExclusion class]:             ../blob/master/src/main/org/audiveris/omr/sig/relation/CrossExclusion.java
[DotFermataRelation class]:         ../blob/master/src/main/org/audiveris/omr/sig/relation/DotFermataRelation.java
[DoubleDotRelation class]:          ../blob/master/src/main/org/audiveris/omr/sig/relation/DoubleDotRelation.java
[EndingBarRelation class]:          ../blob/master/src/main/org/audiveris/omr/sig/relation/EndingBarRelation.java
[EndingSentenceRelation class]:     ../blob/master/src/main/org/audiveris/omr/sig/relation/EndingSentenceRelation.java
[Exclusion class]:                  ../blob/master/src/main/org/audiveris/omr/sig/relation/Exclusion.java
[FermataBarRelation class]:         ../blob/master/src/main/org/audiveris/omr/sig/relation/FermataBarRelation.java
[FermataChordRelation class]:       ../blob/master/src/main/org/audiveris/omr/sig/relation/FermataChordRelation.java
[FermataNoteRelation class]:        ../blob/master/src/main/org/audiveris/omr/sig/relation/FermataNoteRelation.java
[FlagStemRelation class]:           ../blob/master/src/main/org/audiveris/omr/sig/relation/FlagStemRelation.java
[HeadHeadRelation class]:           ../blob/master/src/main/org/audiveris/omr/sig/relation/HeadHeadRelation.java
[HeadStemRelation class]:           ../blob/master/src/main/org/audiveris/omr/sig/relation/HeadStemRelation.java
[KeyAltersRelation class]:          ../blob/master/src/main/org/audiveris/omr/sig/relation/KeyAltersRelation.java
[MarkerBarRelation class]:          ../blob/master/src/main/org/audiveris/omr/sig/relation/MarkerBarRelation.java
[NoExclusion class]:                ../blob/master/src/main/org/audiveris/omr/sig/relation/NoExclusion.java
[Relation class]:                   ../blob/master/src/main/org/audiveris/omr/sig/relation/Relation.java
[RepeatDotBarRelation class]:       ../blob/master/src/main/org/audiveris/omr/sig/relation/RepeatDotBarRelation.java
[RepeatDotPairRelation class]:      ../blob/master/src/main/org/audiveris/omr/sig/relation/RepeatDotPairRelation.java
[SlurHeadRelation class]:           ../blob/master/src/main/org/audiveris/omr/sig/relation/SlurHeadRelation.java
[StemAlignmentRelation class]:      ../blob/master/src/main/org/audiveris/omr/sig/relation/StemAlignmentRelation.java
[StemPortion class]:                ../blob/master/src/main/org/audiveris/omr/sig/relation/StemPortion.java
[Support class]:                    ../blob/master/src/main/org/audiveris/omr/sig/relation/Support.java
[SupportImpacts class]:             ../blob/master/src/main/org/audiveris/omr/sig/relation/SupportImpacts.java
[TimeTopBottomRelation class]:      ../blob/master/src/main/org/audiveris/omr/sig/relation/TimeTopBottomRelation.java
