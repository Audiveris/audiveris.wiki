
___

# "sheet#N.xml" file of a project structure

This document describes in detail the persistent OMR data for sheet #N.
Here is an example abstract (shortened at `system` level):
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

## Organization of this document

This reference documentation goes through the whole list of *elements* and *attributes* that can be
found in an "sheet#N.xml" file of an Audiveris project:

* An *element* is introduced by a level-2 title,
* An *attribute* by a level-3 title.

All elements descriptions are presented naturally in the same order as these elements appear in a
typical "sheet#N.xml" file.
For a direct access to any element, you can use the [index](#elements-index).

The vast majority of elements refer to the `Inter` interface and are in fact sub-classes of the 
`AbstractInter` class. 
For this reason, the common characteristics of all `Inter` elements are presented immediately below.

## <a name="inter"></a>Inter

An [Inter class] instance formalizes an interpretation of a glyph (or a location in the sheet)
as some musical object.

Note that `Inter` is just an interface and many classes implements `Inter`.
All of them are described under the [system](#system) element hierarchy, where they appear under
their own name.

children:
[bounds](#bounds)

### inter.`id`
This ID attribute is the rank of the inter instance within the sheet inter index.
### inter.`grade`
This is the value, between 0.0 and 1.0, assigned to the *intrinsic* quality of this interpretation.
### inter.`ctx-grade`
This is the value, between 0.0 and 1.0, assigned to the *contextual* quality, which depends on the
(intrinsic) grade, possibly augmented by the contribution of supporting elements nearby.
### inter.`frozen`
If present, this attribute signals that this interpretation cannot be challenged any more. 
### inter.`staff`
If present, this attribute is the ID of the containing staff.
For some Inters, such as `beam` or `stem`, there is not always a unique containing staff.
### inter.`glyph`
If present, this attribute is the ID of the underlying glyph.
Not all Inters have an underlying glyph clearly defined.

## <a name="bounds"></a>[inter](#inter)/bounds
All inters have a bounding box, specified in pixels with respect to the top-left corner of the sheet

### bounds.`x`
Integer abscissa of box left side
### bounds.`y`
Integer ordinate of box top side
### bounds.`width`
Integer box width
### bounds.`height`
Integer box height

## <a name="elements-index"></a>Elements Index

The following **alphabetical** index provides a direct access by *element* name:

[alter](#alter),
[alter-head](#alter-head),
[arpeggiato](#arpeggiato),
[articulation](#articulation),
[augmentation](#augmentation),
[augmentation-dot](#augmentation-dot),
[bar](#bar),
[bar-connection](#bar-connection),
[bar-connector](#bar-connector),
[bar-group](#bar-group),
[bass](#bass),
[beam@scale](#scale-beam),
[beam](#beam),
[beam-group](#beam-group),
[beam-head](#beam-head),
[beam-hook](#beam-hook),
[beams@head-chord](#head-chord-beams),
[beams@small-chord](#small-chord-beams),
[beams](#beams),
[beam-stem](#beam-stem),
[bottom](#stem-bottom),
[brace](#brace),
[bracket](#bracket),
[bracket-connector](#bracket-connector),
[chord-arpeggiato](#chord-arpeggiato),
[chord-articulation](#chord-articulation),
[chord-dynamics](#chord-dynamics),
[chord-name](#chord-name),
[chord-name-relation](#chord-name-rel),
[chord-pedal](#chord-pedal),
[chord-sentence](#chord-sentence),
[chord-syllable](#chord-syllable),
[chord-tuplet](#chord-tuplet),
[chord-wedge](#chord-wedge),
[chords@beam](#beam-chords),
[chords@hook](#hook-chords),
[clef](#clef),
[clef-key](#clef-key),
[curve](#curve),
[degree](#degree),
[dot-fermata](#dot-fermata),
[double-dot](#double-dot),
[dynamics](#dynamics),
[ending](#ending),
[ending-bar](#ending-bar),
[ending-sentence](#ending-sentence),
[entry@slots](#slots-entry),
[entry@tables](#tables-entry),
[exclusion](#exclusion),
[extension-point@beam](#beam-extension-point),
[extension-point@flag](#flag-extension-point),
[extension-point@head](#head-extension-point),
[fermata](#fermata),
[fermata-arc](#fermata-arc),
[fermata-bar](#fermata-bar),
[fermata-chord](#fermata-chord),
[fermata-dot](#fermata-dot),
[fermata-note](#fermata-note),
[fingering](#fingering),
[flag](#flag),
[flag-stem](#flag-stem),
[free-glyphs](#free-glyphs),
[fret](#fret),
[glyph](#glyph),
[glyph-index](#glyph-index),
[head](#head),
[head-chord](#head-chord),
[head-head](#head-head),
[head-stem](#head-stem),
[header](#header),
[inter-defs](#inter-defs),
[interline](#interline),
[inter-refs](#inter-refs),
[key@slots](#slots-key),
[key@tables](#tables-key),
[key](#key-sig),
[key-alter](#key-alter),
[key-alters](#key-alters),
[l1](#wedge-l1),
[l2](#wedge-l2),
[ledger](#ledger),
[ledgers](#ledgers),
[ledgers-entry](#ledgers-entry),
[left-barline@measure](#measure-left-barline),
[left-barline@part](#part-left-barline),
[left-leg](#left-leg),
[line@ending](#ending-line),
[line@scale](#scale-line),
[line@staff](#staff-line),
[location](#word-location),
[logical-part](#logical-part),
[lyric-item](#lyric-item),
[lyric-line](#lyric-line),
[marker](#marker),
[measure](#measure),
[median@bar](#bar-median),
[median@connector](#connector-median),
[median@beam](#beam-median),
[mid-barline](#measure-mid-barline),
[no-exclusion](#no-exclusion),
[notes@head-chord](#head-chord-notes),
[notes@rest-chord](#rest-chord-notes),
[notes@small-chord](#small-chord-notes),
[number](#time-pair-number),
[ornament](#ornament),
[p1@bar](#bar-p1),
[p1@connector](#connector-p1),
[p1@beam](#beam-p1),
[p1@ending-line](#ending-line-p1),
[p1@left-leg](#left-leg-p1),
[p2@bar](#bar-p2),
[p2@connector](#connector-p2),
[p2@beam](#beam-p2),
[p2@ending-line](#ending-line-p2),
[p2@left-leg](#left-leg-p2),
[page](#page),
[part](#part),
[pedal](#pedal),
[picture](#picture),
[pivot](#pivot),
[plucking](#plucking),
[point](#point),
[relation](#relation),
[relations](#relations),
[repeat-dot](#repeat-dot),
[repeat-dot-bar](#repeat-dot-bar),
[repeat-dot-pair](#repeat-dot-pair),
[rest](#rest),
[rest-chord](#rest-chord),
[right-barline](#measure-right-barline),
[right-leg](#right-leg),
[root](#root),
[run-table](#run-table),
[scale](#scale),
[sentence](#sentence),
[sheet](#sheet),
[sig](#sig),
[skew](#skew),
[slot](#slot),
[slots](#slots),
[slur](#slur),
[slur-head](#slur-head),
[small-beam](#small-beam),
[small-chord](#small-chord),
[small-flag](#small-flag),
[small-interline](#small-interline),
[stack](#stack),
[staff](#staff),
[staff-barline](#staff-barline),
[stem@scale](#scale-stem),
[stem](#stem),
[stem-alignment](#stem-alignment),
[system](#system),
[tables](#tables),
[time-pair](#time-pair),
[time-top-bottom](#time-top-bottom),
[time-whole](#time-whole),
[top](#stem-top),
[tuplet@stack](#stack-tuplet),
[tuplet@measure](#measure-tuplet),
[value@slots](#slots-value),
[value@tables](#tables-value),
[voice](#voice),
[wedge](#wedge),
[whole-rest-chord](#whole-rest-chord),
[word](#word),
[words](#words)


## <a name="sheet"></a>sheet
This is the global wrapping element for a [Sheet class].

children:
[picture](#picture),
[scale](#scale),
[skew](#skew),
[page](#page),
[glyph-index](#glyph-index) 

### sheet.`number`
Sheet number within containing book. This is a duplication of information, since this number already
appears in the folder name and the file name, but this is meant for clarity.

### sheet.`last-persistent-id`
IDs of instances of `Glyph` and `Inter` (sub-)classes share the same scope within their containing 
sheet.
This attribute provides the last ID used so far in this sheet scope, so the next registered instance
of either `Glyph` or `Inter`, if any in the following step, will be assigned the next ID value.

## <a name="picture"></a>[sheet](#sheet)/picture
Information about the sheet image and its various tables available in a [Picture class] instance.

children:
[tables](#tables)

### picture.`width`
Picture width, in pixels

### picture.`height`
Picture height, in pixels

## <a name="tables"></a>[sheet](#sheet)/[picture](#picture)/tables
Map of available tables.

children:
[entry](#tables-entry)

## <a name="tables-entry"></a>[sheet](#sheet)/[picture](#picture)/[tables](#tables)/entry
One entry per table

children:
[key](#tables-key),
[value](#tables-value)

## <a name="tables-key"></a>[sheet](#sheet)/[picture](#picture)/[tables](#tables)/[entry](#tables-entry)/key
Entry key (`BINARY` or `HEAD_SPOTS`)

## <a name="tables-value"></a>[sheet](#sheet)/[picture](#picture)/[tables](#tables)/[entry](#tables-entry)/value
Entry value

### value.`path`
Path to the corresponding XML file within the sheet folder.

<!-- scale -->

## <a name="scale"></a>[sheet](#sheet)/scale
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
[interline](#interline),
[small-interline](#small-interline),
[beam](#scale-beam),
[stem](#scale-stem)

## <a name="scale-line"></a>[sheet](#sheet)/[scale](#scale)/line
Staff line thickness, as a triplet of integer values in [LineScale class].
### line.`min`
Minimum value
### line.`main`
Most frequent value
### line.`max`
Maximum value

## <a name="interline"></a>[sheet](#sheet)/[scale](#scale)/interline
Typical staff interline, value measured from line center to line center.
It is a triplet of integer values in [InterlineScale class].
### interline.`min`
Minimum value
### interline.`main`
Most frequent value
### interline.`max`
Maximum value

## <a name="small-interline"></a>[sheet](#sheet)/[scale](#scale)/small-interline
The sheet may exhibit two populations of staves (one smaller, one larger).
In such case this `small-interline` element is present and describes the smaller size,
while the `interline` element describes the larger size.
### small-interline.`min`
Minimum value
### small-interline.`main`
Most frequent value
### small-interline.`max`
Maximum value

## <a name="scale-beam"></a>[sheet](#sheet)/[scale](#scale)/beam
Scaling of beams within the sheet, as a [BeamScale class] instance..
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

## <a name="scale-stem"></a>[sheet](#sheet)/[scale](#scale)/stem
Scaling of stems thickness within the sheet, as a [StemScale class] instance.
### stem.`mean-thickness`
Most frequent integer value of (horizontal) thickness of stems.
### stem.`max-thickness`
Maximum integer value of (horizontal) thickness of stems.

## <a name="skew"></a>[sheet](#sheet)/skew
Global rotation of the sheet, as a [Skew class] instance.

### skew.`slope`
Average value (as a double) of observed tangent of rotation angle. 
Value is positive for clockwise rotation angle.

<!-- page -->

## <a name="page"></a>[sheet](#sheet)/page
A [Page class] instance is a sequence of systems in the sheet that belong to the same movement.

Generally there is exactly one page per sheet.
But an invalid sheet will contain no page at all.
And a sheet with a movement start in the middle of the sheet will contain two pages.

children:
[logical-part](#logical-part),
[system](#system)

### page.`id`
Rank of this page in the containing sheet
### page.`movement-start`
This boolean indicates if the first system in the page is a movement start (system is left indented).
### page.`measure-count`
Number of measures in this page
### page.`measure-delta-id`
Increase of measure ID in this page (sometimes smaller than `measure-count`)

## <a name="logical-part"></a>[sheet](#sheet)/[page](#page)/logical-part
Describes a [LogicalPart class] detected in this page (and implemented by `part` elements in page systems)
### logical-part.`id`
Rank of the logical part in page
### logical-part.`staff-count`
Number of staves in this logical part
### logical-part.`name`
Name assigned to this logical part

<!-- system -->

## <a name="system"></a>[sheet](#sheet)/[page](#page)/system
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
[stack](#stack),
[part](#part),
[free-glyphs](#free-glyphs),
[sig](#sig)

### system.`id`
Rank of this system in containing `sheet` (rather than in containing `page`).

### system.`indented`
This boolean indicates if the system is left indented (indicating a movement start and thus
leading to a new page).
By definition, this can only happen in the very first system in the page.

<!-- stack -->

## <a name="stack"></a>[sheet](#sheet)/[page](#page)/[system](#system)/stack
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
  <tuplet shape="TUPLET_THREE" glyph="5270" grade="0.786" ctx-grade="0.786" staff="6" id="5826">
    <bounds x="1320" y="2287" w="19" h="24"></bounds>
  </tuplet>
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
[slot](#slot),
[tuplet](#stack-tuplet)

### stack.`id`
Integer part of measure (stack) ID within the containing `page`.

Special cases:

* Value can be 0 for a pickup measure (stack).

* First and second halves of a repeat measure (stack) can share the same integer value
(`n` for first half and `Xn` for second half).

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
If present, this boolean signals that stack is abnormal.

### stack.`repeat`
A `repeat` attribute is present when the measure (stack) contains a repeat sign
(value can be `LEFT` or `RIGHT` or both).

## <a name="slot"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[stack](#stack)/slot
Definition of a time [Slot class] in the measure stack.
### slot.`id`
Rank of time slot within containing stack
### slot.`x-offset`
Integer abscissa offset since measure start
### slot.`time-offset`
Rational value of time offset since measure start
### slot.`suspicious`
Boolean value that indicates that this time slot is suspicious

## <a name="stack-tuplet"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[stack](#stack)/tuplet
A `tuplet` element generally appears as a child of [measure](#measure).
But it appears as a direct child of [stack](#stack) when it cannot be assigned to a precise measure.

See description at [tuplet@measure](#measure-tuplet) 

<!-- part -->

## <a name="part"></a>[sheet](#sheet)/[page](#page)/[system](#system)/part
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
[staff](#staff),
[left-barline](#part-left-barline),
[measure](#measure),
[lyric-line](#lyric-line),
[slur](#slur)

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

## <a name="staff"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/staff
A [Staff class] instance (with imposed number of 5 lines today), and all its related material.

```xml
<staff id="2" left="378" right="2397">
    <line thickness="2.7" glyph="108">
        ...
    </line>
    <line thickness="1.8" glyph="109">
        ...
    </line>
    ...
    <header start="379" stop="592">
        ...
    </header>
    <bar staff-end="LEFT" width="4.0" shape="THIN_BARLINE" glyph="7" grade="0.800" ctx-grade="0.967" staff="2" id="19">
        ...
    </bar>
    ...
    <head anchor="RIGHT_STEM" pitch="-5.0" shape="NOTEHEAD_BLACK" glyph="1278" grade="0.671" frozen="true" ctx-grade="0.874" staff="2" id="1279">
        ...
    </head>
    ...
    <rest pitch="-5.6" shape="ONE_16TH_REST" glyph="4084" grade="0.800" frozen="true" ctx-grade="0.800" staff="2" id="4166"/>
    ...
</staff>
```
children:
[line](#staff-line),
[header](#header),
[bar](#bar),
[head](#head),
[rest](#rest)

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

## <a name="staff-line"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/line
Element `line` represents a [StaffLine class] instance.

children:
[point](#point)

### line.`thickness`
Average thickness (as a double) of the staff line.
### line.`glyph`
ID of the underlying glyph.

## <a name="point"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[line](#staff-line)/point
Each defining point, as an instance of [Point2D class], for the staff line.
(perhaps we could reduce the number of defining points when staff line is really straight?)
### point.`x`
Point abscissa (as a double)
### point.`y`
Point ordinate (as a double)

<!-- header -->

## <a name="header"></a></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/header
This element describes the staff header ([StaffHeader class]), generally composed of the horizontal 
sequence of a clef, perhaps followed by a key signature, perhaps followed by a time signature.

```xml
<header start="379" stop="592">
    <clef kind="TREBLE" pitch="0.1" shape="G_CLEF" glyph="148" grade="0.796" frozen="true" ctx-grade="0.958" staff="1" id="149">
        <bounds x="399" y="550" w="49" h="139"/>
    </clef>
    <key fifths="3" grade="0.961" frozen="true" ctx-grade="0.992" staff="1" id="193">
        <bounds x="471" y="546" w="60" h="89"/>
        <key-alter pitch="-4" shape="SHARP" glyph="173" grade="0.74" frozen="true" ctx-grade="0.96" staff="1" id="190">
            <bounds x="471" y="555" w="18" h="52"/>
        </key-alter>
        <key-alter pitch="-1" shape="SHARP" glyph="174" grade="0.736" frozen="true" ctx-grade="0.96" staff="1" id="191">
            <bounds x="492" y="580" w="18" h="55"/>
        </key-alter>
        <key-alter pitch="-5" shape="SHARP" glyph="189" grade="0.763" frozen="true" ctx-grade="0.964" staff="1" id="192">
            <bounds x="513" y="546" w="18" h="51"/>
        </key-alter>
    </key>
    <time-whole time-rational="2/4" shape="TIME_TWO_FOUR" glyph="240" grade="0.8" frozen="true" staff="1" id="241">
        <bounds x="565" y="582" w="27" h="75"/>
    </time-whole>
</header>
```
children:
[clef](#clef),
[key](#key-sig),
[time-whole](#time-whole),
[time-pair](#time-pair)

### header.`start`
Integer abscissa at beginning of header area
### header.`stop`
Integer abscissa at end of header area

## <a name="clef"></a></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[header](#header)/clef
This element represents a Clef ([ClefInter class]) candidate.
### clef.`kind`
`TREBLE`, `BASS`, `ALTO`, `TENOR` or `PERCUSSION`
### clef.`pitch`
Vertical pitch position on the staff.
In a 5-line staff, 0 is mid line, -4 top line, +4 bottom line
### clef.`shape`
Shape of the clef: `G_CLEF`, `G_CLEF_8VA`, `G_CLEF_8VB`, `C_CLEF`, `F_CLEF`, `F_CLEF_8VA`, 
`F_CLEF_8VB` or `PERCUSSION_CLEF`

## <a name="key-sig"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[header](#header)/key
Optional element to describe a key signature ([KeyInter class]).

children:
[key-alter](#key-alter)

### key.`fifths`
A non-zero integer value, from -7 for 7 flats to 7 for 7 sharps.
### key.`grade`
Grade computed for the key signature.
### key.`ctx-grade`
Contextual grade computed for the key signature.
### key.`staff`
Related staff.
### key.`id`
ID assigned to this inter.

## <a name="key-alter"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[header](#header)/[key](#key-sig)/key-alter
An alteration sign ([KeyAlterInter class]), either a flat or a sharp (natural sign is not yet handled 
in a key signature)
### key-alter.`pitch`
Vertical pitch position on the staff.
### key-alter.`shape`
`FLAT` or `SHARP`

## <a name="time-whole"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[header](#header)/time-whole
Element for a whole time signature ([TimeWholeInter class])
### time-whole.`time-rational`
Time rational value, such as *3/4* or *6/8*
### time-whole.`shape`
Standard shape `COMMON_TIME` or `CUT_TIME`.
Or one of predefined time combos: `TIME_FOUR_FOUR`, `TIME_TWO_TWO`, `TIME_TWO_FOUR`, 
`TIME_THREE_FOUR`, `TIME_FIVE_FOUR`, `TIME_THREE_EIGHT` or `TIME_SIX_EIGHT`.

## <a name="time-pair"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[header](#header)/time-pair
Element for a time signature defined as a pair ([TimePairInter class]) of numbers: numerator and denominator.
```xml
<time-pair time-rational="4/4" grade="0.798" frozen="true" ctx-grade="0.798" staff="1" id="277">
    <bounds x="444" y="796" w="26" h="68"/>
    <number side="TOP" value="4" shape="TIME_FOUR" glyph="253" grade="0.797" frozen="true" ctx-grade="0.952" staff="1" id="254">
        <bounds x="444" y="796" w="25" h="32"/>
    </number>
    <number side="BOTTOM" value="4" shape="TIME_FOUR" glyph="249" grade="0.799" frozen="true" ctx-grade="0.952" staff="1" id="257">
        <bounds x="445" y="832" w="25" h="32"/>
    </number>
</time-pair>
```
children:
[number](#time-pair-number)

### time-pair.`time-rational`
Time rational value, such as *3/4* or *6/8*
### time-pair.`grade`
Grade computed for this inter.
### time-pair.`ctx-grade`
Contextual grade computed for this inter.
### time-pair.`staff`
Related staff.
### time-pair.`id`
ID assigned to this inter.

## <a name="time-pair-number"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[header](#header)/[time-pair](time-pair)/number
One element for each number ([TimeNumberInter class]) in pair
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

<!-- bar -->

## <a name="bar"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/bar
This element represents the physical barline portion ([BarlineInter class]) between top line and bottom 
line of a staff.

```xml
<bar staff-end="LEFT" width="4" shape="THIN_BARLINE" glyph="7" grade="0.8" ctx-grade="0.944" staff="1" id="8">
    <bounds x="375" y="581" w="4" h="75"/>
    <median>
        <p1 x="376.5" y="581"/>
        <p2 x="376.5" y="656"/>
    </median>
</bar>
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

## <a name="bar-median"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[bar](#bar)/median
Definition of median segment ([Line2D class]) of the barline

children:
[p1](#bar-p1),
[p2](#bar-p2)

## <a name="bar-p1"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[bar](#bar)/[median](#bar-median)/p1
Top middle point ([Point2D class])
### p1.`x`
Abscissa (double)
### p1.`y`
Ordinate (double)

## <a name="bar-p2"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[bar](#bar)/[median](#bar-median)/p2
Bottom middle point ([Point2D class])
### p2.`x`
Abscissa (double)
### p2.`y`
Ordinate (double)

<!-- ledgers -->

## <a name="ledgers"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/ledgers
This optional element defines all ledgers for the staff, organized according to their vertical 
position with respect to the staff.

```xml
<ledgers>
    <ledgers-entry index="-1">
        <ledger shape="LEDGER" glyph="1216" grade="0.765" ctx-grade="0.765" staff="6" id="1217">
            <bounds x="467" y="1901" w="35" h="4"/>
        </ledger>
        <ledger shape="LEDGER" glyph="1224" grade="0.765" ctx-grade="0.765" staff="6" id="1225">
            <bounds x="585" y="1901" w="34" h="4"/>
        </ledger>
        <ledger shape="LEDGER" glyph="1218" grade="0.765" ctx-grade="0.765" staff="6" id="1219">
            <bounds x="997" y="1901" w="35" h="4"/>
        </ledger>
        <ledger shape="LEDGER" glyph="1220" grade="0.765" ctx-grade="0.765" staff="6" id="1221">
            <bounds x="2023" y="1901" w="35" h="4"/>
        </ledger>
    </ledgers-entry>
    <ledgers-entry index="1">
        <ledger shape="LEDGER" glyph="1242" grade="0.765" ctx-grade="0.765" staff="6" id="1243">
            <bounds x="1352" y="2013" w="35" h="4"/>
        </ledger>
        <ledger shape="LEDGER" glyph="1244" grade="0.765" ctx-grade="0.765" staff="6" id="1245">
            <bounds x="2329" y="2013" w="34" h="4"/>
        </ledger>
    </ledgers-entry>
</ledgers>
```

children:
[ledgers-entry](#ledgers-entry)

## <a name="ledgers-entry"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[ledgers](#ledgers)/ledgers-entry
One entry per vertical position, ordered by increasing index value

children:
[ledger](#ledger)

### ledgers-entry.`index`
Ledger staff-relative position: -1, -2, -3, etc above the staff and 1, 2, 3, etc below the staff

## <a name="ledger"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[ledgers](#ledgers)/[ledgers-entry](#ledgers-entry)/ledger
One element per ledger ([LedgerInter class]), ordered horizontally, for the same index (position) value
### ledger.`shape`
Always `LEDGER`

<!-- head -->

## <a name="head"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/head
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
### head.`frozen`
Indicates that this inter cannot be called into question anymore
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

## <a name="pivot"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/[head](#head)/pivot
Pivot point ([Point class]) chosen for template.
### pivot.`x`
Integer abscissa of pivot
### pivot.`y`
Integer ordinate of pivot

<!-- rest -->

## <a name="rest"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[staff](#staff)/rest
Defines a rest sign ([RestInter class]).
```xml
<rest pitch="0.5" shape="ONE_16TH_REST" glyph="3639" grade="0.8" frozen="true" ctx-grade="0.8" staff="1" id="3788">
    <bounds x="655" y="603" w="24" h="55"/>
</rest>
```
### rest.`frozen`
Indicates that this inter cannot be called into question anymore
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


## <a name="part-left-barline"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/left-barline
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
[staff-barline](#staff-barline)

## <a name="staff-barline"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[left-barline](#part-left-barline)/staff-barline
A staff logical barline ([StaffBarline class]) is a horizontal sequence of one or several (staff) 
physical barlines ([BarlineInter class]).
This element value is the sequence of related physical `BarlineInter` instances IDs.

For example a double barline will give a logical barline composed of two physical barlines.

A physical back-to-back barline configuration (typical a thin-thick-thin sequence) will lead to
two logical barlines (first for thin-thick, and second for thick-thin). In that case, the physical 
thick `BarlineInter` instance in the middle is shared by the two logical barlines.

<!-- measure -->

## <a name="measure"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/measure
This element represents the content of an instance of [Measure class], delimited vertically by first
and last staves of the containing part and horizontally by left and right barlines (usually).

```xml
<measure id="0">
    <right-barline>
        <staff-barline>23</staff-barline>
        <staff-barline>33</staff-barline>
    </right-barline>
    <head-chord stem="2389" grade="0.8" frozen="true" ctx-grade="0.8" staff="2" id="2806">
        <bounds x="655" y="766" w="24" h="78"/>
        <notes>1489</notes>
    </head-chord>
    <rest-chord grade="0.8" frozen="true" ctx-grade="0.8" staff="3" id="3804">
        <bounds x="655" y="1053" w="24" h="55"/>
        <notes>3789</notes>
    </rest-chord>
    <voice id="1">
        <slots>
            <entry>
                <key>1</key>
                <value chord="2806" status="BEGIN"/>
            </entry>
        </slots>
    </voice>
    <voice id="2">
        <slots>
            <entry>
                <key>1</key>
                <value chord="3804" status="BEGIN"/>
            </entry>
        </slots>
    </voice>
</measure>
```

children:
[left-barline](#measure-left-barline),
[mid-barline](#measure-mid-barline),
[right-barline](#measure-right-barline),
[beam-group](#beam-group),
[head-chord](#head-chord),
[rest-chord](#rest-chord),
[flag](#flag),
[augmentation-dot](#augmentation-dot),
[tuplet](#measure-tuplet),
[voice](#voice)

### measure.`id`
This information duplicates the ID defined at measure stack level.

## <a name="measure-left-barline"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/left-barline
This ([PartBarline class]) element exists only in the rare case when the measure has a dedicated 
logical barline on the left side (which is neither the part left-barline if any, nor the 
right-barline of the preceding measure).

Same as [part/left-barline](#part-left-barline)

## <a name="measure-mid-barline"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/mid-barline
This element defines a logical barline in the middle of the measure.

Same as [part/left-barline](#part-left-barline)

## <a name="measure-right-barline"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/right-barline
This element defines the logical barline on the right side of the measure, which is the case for
a vast majority of measures.

Same as [part/left-barline](#part-left-barline)

## <a name="beam-group"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/beam-group
List of groups of beams in this measure.
A "group" of beams ([BeamGroup class]) is a set of beams inter-connected via stems.

children:
[beams](#beams)

### beam-group.`id`
Rank of this beam group within containing measure.

### beam-group.`multi-staff`
This boolean indicates that the beam group spans several staves.

## <a name="beams"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/[beam-group](#beam-group)/beams
This element lists the references of the beams (subclasses of [AbstractBeamInter class]) contained
in the group.

## <a name="head-chord"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/head-chord
This instance of [HeadChordInter class] defines a chord of one or several standard head(s).

In a chord, all notes are assumed to have the same duration. Otherwise, the chord should be further
split.

```xml
<head-chord stem="2416" grade="0.679" frozen="true" ctx-grade="0.679" staff="2" id="2814">
    <bounds x="1506" y="872" w="48" h="93"/>
    <notes>1561 1537</notes>
    <beams>1078 1077</beams>
</head-chord>
```
children:
[notes](#head-chord-notes),
[beams](#head-chord-beams)

### head-chord.`stem`
Reference of chord stem, if any.
### head-chord.`frozen`
Indicates that this inter cannot be called into question anymore
### head-chord.`grade`
Grade computed for this inter
### head-chord.`id`
ID assigned to this inter

## <a name="head-chord-notes"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/[head-chord](#head-chord)/notes
List of references of heads in the chord.

## <a name="head-chord-beams"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/[head-chord](#head-chord)/beams
List of references of beams this chord is linked to.

## <a name="rest-chord"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/rest-chord
This instance of [RestChordInter class] defines a chord of just one rest (to be consistent with other chords).

```xml
<rest-chord grade="0.8" frozen="true" ctx-grade="0.8" staff="1" id="3803">
    <bounds x="655" y="603" w="24" h="55"/>
    <notes>3788</notes>
</rest-chord>
```

children:
[notes](#rest-chord-notes)
### rest-chord.`frozen`
Indicates that this inter cannot be called into question anymore
### rest-chord.`grade`
Grade computed for this inter
### rest-chord.`id`
ID assigned to this inter

## <a name="rest-chord-notes"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/[rest-chord](#head-chord)/notes
Reference of the chord (single) rest.

## <a name="flag"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/flag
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

## <a name="augmentation-dot"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/augmentation-dot
[AugmentationDotInter class] defines a dot interpreted as an augmentation symbol linked (via an 
instance of [AugmentationRelation class]) to each potentially augmented entity: note (head or rest)
or other augmentation dot.

## <a name="measure-tuplet"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/tuplet
[TupletInter class] represents a tuplet sign (3 or 6).
Embraced chords are linked via [ChordTupletRelation class] instances.

A `tuplet` element generally appears as a child of [measure](#measure).
But it appears as a direct child of [stack](#stack) when it cannot be assigned to a precise measure.

```xml
<tuplet shape="TUPLET_THREE" glyph="3728" grade="0.792" frozen="true" ctx-grade="0.906" staff="3" id="4341">
    <bounds x="438" y="1188" w="22" h="33"/>
</tuplet>
```
### tuplet.`shape`
One of:

    TUPLET_THREE    // 3
    TUPLET_SIX      // 6

<!-- voice -->

## <a name="voice"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/voice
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

## <a name="whole-rest-chord"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/[voice](#voice)/whole-rest-chord
If a voice is assigned to a whole/multi rest, then this rest chord ([RestChordInter class])
is referenced by the voice, and the slots table is left empty.

## <a name="slots"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/[voice](#voice)/slots
Map that provides chord information for each time slot.
## <a name="slots-entry"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/[voice](#voice)/[slots](#slots)/entry
## <a name="slots-key"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/[voice](#voice)/[slots](#slots)/[entry](#slots-entry)/key
Slot ID within measure stack
## <a name="slots-value"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[measure](#measure)/[voice](#voice)/[slots](#slots)/[entry](#slots-entry)/value
this instance of [SlotVoice class] defines which chord represents the voice in given slot, and how.
### value.`chord`
Reference of chord (head-chord or rest-chord).
### value.`status`
One of:

    BEGIN    // chord begins at this slot
    CONTINUE // chord is still active at this slot
### value.`excess`
Rational value of duration excess, if any, for this voice within the measure.


## <a name="lyric-line"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/lyric-line
[LyricLineInter class] is a specific sentence (with `Lyrics` role) formalized as a horizontal 
sequence of [LyricItemInter class] instances.

```xml
<lyric-line number="1" font="S-41" role="Lyrics" shape="TEXT" grade="0.695" ctx-grade="0.695" staff="4" id="3336">
    <bounds x="328" y="1121" w="2045" h="38"/>
    <words>3314 3315 3316 3317 3318 3319 3320 3321 3322 3323 3324 3325 3326 3327 3328 3329 3330 3331 3332 3333 3334 3335</words>
</lyric-line>
```

See description of [sentence](#sentence) attributes.

### lyric-line.`number`
The (1-based) number of this line within the part lyric lines, ordered vertically.
### lyric-line.`role`
Always `Lyrics`

## <a name="slur"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/slur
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

## <a name="curve"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[part](#part)/[slur](#slur)/curve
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

## <a name="free-glyphs"></a>[sheet](#sheet)/[page](#page)/[system](#system)/free-glyphs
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

## <a name="sig"></a>[sheet](#sheet)/[page](#page)/[system](#system)/sig
This instance of [SIGraph class] describes the *Symbol Interpretation Graph* (vertices and edges)
for the system at hand.

```xml
<sig>
    <inter-refs> ... </inter-refs>
    <inter-defs>
        ...
    </inter-defs>
    <relations>
        ...
    </relations>
</sig>
```

children:
[inter-refs](#inter-refs),
[inter-defs](#inter-defs),
[relations](#relations)

## <a name="inter-refs"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/inter-refs
Many [Inter class] instances are already defined by containment in XML system hierarchy.
For convenience, we keep here a list of references to these instances defined in some other element.
```xml
<inter-refs>8 12 14 16 18 19 23 25 27 29 30 33 34 35 36 149 151 173 175 177 179 181 183 185 187 189 191 192 193 194 200 216 232 1041 1043 1045 1047 1049 1051 1279 1285 1291 1303 1309 1321 1331 1337 1343 1351 1357 1363 1369 1375 1381 1389 1395 1405 1413 1439 1445 1459 1467 1475 1488 1498 1508 1518 1524 1534 1540 1544 1548 1558 1564 1568 3262 3263 3264 3265 3266 3267 3268 3269 3270 3271 3272 3273 3274 3275 3276 3277 3278 3279 3280 3281 3282 3283 3284 3285 3286 3288 3289 3290 3291 3292 3293 3294 3296 3297 3298 3299 3300 3301 3470 3478 3491 3500 3506 3511 3513 3525 3527 3530 3541 3565 3570 3631 3633 3670 3929 3930 3935 3936 3941 3942 4153 4170 4169 4152 4171 4159 4172 4165 4173 4166 4168 4174</inter-refs>
```

## <a name="inter-defs"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/inter-defs
Some [Inter class] instances are not explicitly contained (and thus defined) by an element in 
system hierarchy.
They are generally simply linked (via a relation) to another `Inter` instance, like a "repeat dot" 
([RepeatDotInter class]) is linked to a close "barline" ([BarlineInter class]) for example.

All these not-contained (or perhaps *not-yet-contained*) `Inter` instances have their definition
here in the XML document.
So this `inter-defs` element is a wrapper for many instances of subclasses of [Inter class].

children #1: (alphabetical list of classes already defined as potentially contained in [part](#part)
hierarchy and that can also have instances here as direct children of `inter-defs` element)  
[clef](#clef),
[key](#key-sig),
[time-pair](time-pair),
[time-whole](time-whole)

children #2: (alphabetical list of classes that can appear only here as direct children of `inter-defs`
element)  
[alter](#alter),
[arpeggiato](#arpeggiato),
[articulation](#articulation),
[bar-connector](#bar-connector),
[beam-hook](#beam-hook),
[beam](#beam),
[brace](#brace),
[bracket-connector](#bracket-connector),
[bracket](#bracket),
[chord-name](#chord-name),
[dynamics](#dynamics),
[ending](#ending),
[fermata-arc](#fermata-arc),
[fermata-dot](#fermata-dot),
[fermata](#fermata),
[fingering](#fingering),
[fret](#fret),
[lyric-item](#lyric-item),
[marker](#marker),
[ornament](#ornament),
[pedal](#pedal),
[plucking](#plucking),
[repeat-dot](#repeat-dot),
[sentence](#sentence),
[small-beam](#small-beam),
[small-chord](#small-chord),
[small-flag](#small-flag),
[stem](#stem),
[wedge](#wedge),
[word](#word)

Nota: all the children #2 described here below are instances of subclasses of [Inter class].
As such, they all provide the common [inter](#inter) attributes (`glyph`, `grade`, `ctx-grade`,
`frozen`, `staff` and `id`) and `bounds` sub-element.
There is thus no need to replicate these descriptions for each element, except where any special 
case is encountered.

## <a name="alter"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/alter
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

## <a name="arpeggiato"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/arpeggiato
[ArpeggiatoInter class] defines the arpeggiato notation along the heads of a chord.
### arpeggiato.`shape`
Always `ARPEGGIATO`

## <a name="articulation"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/articulation
[ArticulationInter class] defines an articulation related to a chord.

### articulation.`shape`
One of:

    ACCENT
    MARCATO
    STACCATISSIMO
    STACCATO
    TENUTO

## <a name="bar-connector"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/bar-connector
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

## <a name="connector-median"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[bar-connector](#bar-connector)/median
Definition of rather vertical median segment ([Line2D class]) of the connector.

children:
[p1](#connector-p1),
[p2](#connector-p2)

## <a name="connector-p1"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[bar-connector](#bar-connector)/[median](#connector-median)/p1
Top middle point ([Point2D class])
### p1.`x`
Abscissa (double)
### p1.`y`
Ordinate (double)

## <a name="connector-p2"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[bar-connector](#bar-connector)/[median](#connector-median)/p2
Bottom middle point ([Point2D class])
### p2.`x`
Abscissa (double)
### p2.`y`
Ordinate (double)

## <a name="bracket-connector"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/bracket-connector
[BracketConnectorInter class] defines a concrete vertical connector between two instances of 
[BracketInter class] instances, just like a `BarConnector` between two `Barline` instances.

Same elements and attributes as [bar-connector](#bar-connector), except `shape` attribute set to 
`BRACKET_CONNECTOR`.

## <a name="bracket"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/bracket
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
ALways `BRACKET`

## <a name="beam"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/beam
[BeamInter class] defines a beam linked to several stems (at least one on each horizontal side, plus
perhaps others in the middle). See also [beam-hook](#beam-hook).

```xml
<beam height="9.1" shape="BEAM" grade="0.664" ctx-grade="0.964" id="1072">
    <bounds x="789" y="941" w="195" h="48"/>
    <median>
        <p1 x="789" y="983.4"/>
        <p2 x="983" y="946.5"/>
    </median>
    <chords>2842 2843 2844 2845</chords>
</beam>
```
Note there is no underlying `glyph` defined for a `beam` (or `beam-hook`), the area is handled as
a parallelogram.
There is no related `staff` either, because a beam may be "shared" between two staves.
### beam.`height`
Vertical thickness (as a double) of beam.
### beam.`shape`
Always `BEAM`

## <a name="beam-median"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[beam](#beam)/median
Definition of (rather horizontal) median segment ([Line2D class]) of the beam.

children:
[p1](#beam-p1),
[p2](#beam-p2)

## <a name="beam-p1"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[beam](#beam)/[median](#beam-median)/p1
Left center point ([Point2D class])
### p1.`x`
Abscissa (double)
### p1.`y`
Ordinate (double)

## <a name="beam-p2"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[beam](#beam)/[median](#beam-median)/p2
Right center point ([Point2D class])
### p2.`x`
Abscissa (double)
### p2.`y`
Ordinate (double)

## <a name="beam-chords"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[beam](#beam)/chords
List of references to connected chords.

## <a name="beam-hook"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/beam-hook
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

## <a name="brace"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/brace
[BraceInter class] defines a curly brace on the left side of staves, embracing 2 or more staves, to
define either a part or a group.

```xml
<brace shape="BRACE" glyph="1" grade="0.8" ctx-grade="0.8" id="2">
    <bounds x="347" y="806" w="18" h="301"/>
</brace>
```
### brace.`shape`
Always `BRACE`

## <a name="chord-name"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/chord-name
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

## <a name="root"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[chord-name](#chord-name)/root
Root note of the chord.

### root.`step`
One of `A`, `B`, `C`, `D`, `E`, `F`, `G`

### root.`alter`
Optional alteration value: 1 for sharp, -1 for flat

## <a name="bass"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[chord-name](#chord-name)/bass
Bass note of the chord, if any.

### bass.`step`
One of `A`, `B`, `C`, `D`, `E`, `F`, `G`

### bass.`alter`
Optional alteration value: 1 for sharp, -1 for flat

## <a name="degree"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[chord-name](#chord-name)/degree
Degree information if any (there may be several elements).

### degree.`value`
nth value of the degree, with respect to the chord root.
### degree.`alter`
Optional alteration value: 1 for sharp, -1 for flat
### degree.`type`
Operation: `ADD`, `ALTER` or `SUBTRACT` 
### degree.`text`
Specific text display for degree operation, if any.

## <a name="dynamics"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/dynamics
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

## <a name="ending"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/ending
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

## <a name="left-leg">   </a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[ending](#ending)/left-leg
Defines the vertical leg, implemented by [Line2D class] on left side of ending line.

children:
[p1](#left-leg-p1),
[p2](#left-leg-p2)

## <a name="left-leg-p1"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[ending](#ending)/[left-leg](#left-leg)/p1
Top point of leg ([Point2D class])
### p1.`x`
Abscissa (double)
### p1.`y`
Ordinate (double)

## <a name="left-leg-p2"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[ending](#ending)/[left-leg](#left-leg)/p2
Bottom point of leg ([Point2D class])
### p2.`x`
Abscissa (double)
### p2.`y`
Ordinate (double)

## <a name="ending-line"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[ending](#ending)/line
Defines the horizontal ending line, implemented by [Line2D class].

children:
[p1](#ending-line-p1),
[p2](#ending-line-p2)

## <a name="ending-line-p1"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[ending](#ending)/[line](#ending-line)/p1
Left point of ending line ([Point2D class])
### p1.`x`
Abscissa (double)
### p1.`y`
Ordinate (double)

## <a name="ending-line-p2"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[ending](#ending)/[line](#ending-line)/p2
Right point of ending line ([Point2D class])
### p2.`x`
Abscissa (double)
### p2.`y`
Ordinate (double)

## <a name="right-leg"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[ending](#ending)/right-leg
Optional element for a vertical leg on right side of ending line, similar to [left-leg](#left-leg).

## <a name="fermata-arc"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/fermata-arc
[FermataArcInter class] defines an arc considered as part of a fermata.

## <a name="fermata-dot"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/fermata-dot
[FermataDotInter class] defines a dot considered as part of a fermata.

## <a name="fermata"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/fermata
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

## <a name="fingering"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/fingering
[FingeringInter class] gives fingering indication, typically for guitar left-hand.

## <a name="fret"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/fret
[FretInter class] gives fret number indication, typically for guitar left-hand.

## <a name="lyric-item"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/lyric-item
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

## <a name="marker"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/marker
[MarkerInter class] defines a score marker.
### marker.`shape`
One of:

    CODA
    SEGNO
    DAL_SEGNO
    DA_CAPO

## <a name="ornament"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/ornament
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

## <a name="pedal"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/pedal
[PedalInter class] defines a pedal (start) or pedal up (stop) event.

```xml
<pedal shape="PEDAL_MARK" glyph="3795" grade="0.787" ctx-grade="0.787" id="3796">
    <bounds x="637" y="1125" w="60" h="38"/>
</pedal>
```
### pedal.`shape`
Either `PEDAL_MARK` or `PEDAL_UP_MARK`

## <a name="plucking"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/plucking
[PluckingInter class] defines plucking indication typically for guitar right-hand.
### plucking.`letter`
Either 'p', 'm', 'i' or 'a'.

## <a name="repeat-dot"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/repeat-dot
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

## <a name="sentence"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/sentence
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

## <a name="words">[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[sentence](#sentence)/words
List of references to contained [WordInter class] instances.

## <a name="word"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/word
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

## <a name="word-location"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[word](#word)/location
Location of word start within sheet.
### location.`x`
Integer abscissa of word
### location.`y`
Integer *baseline* ordinate of word

## <a name="small-beam"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/small-beam
[SmallBeamInter class] is a cue beam. Same description as [beam](#beam) but with a `SMALL_BEAM` shape.

## <a name="small-chord"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/small-chord
This instance of [SmallChordInter class] defines a chord of one or several cue heads.

children:
[notes](#small-chord-notes),
[beams](#small-chord-beams)

### small-chord.`stem`
Reference of chord stem, if any.
### small-chord.`frozen`
Indicates that this inter cannot be called into question anymore
### small-chord.`grade`
Grade computed for this inter
### small-chord.`id`
ID assigned to this inter

## <a name="small-chord-notes"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[small-chord](#small-chord)/notes
List of references of cue heads in the chord.

## <a name="small-chord-beams"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[small-chord](#small-chord)/beams
List of references of small beams this chord is linked to.

## <a name="small-flag"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/small-flag
[SmallFlagInter class] is a  cue [flag](#flag).

## <a name="stem"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/stem
[StemInter class] defines a vertical segment as a stem.

Note there is no `staff` attribute for a stem, because it may embrace two staves.

```xml
<stem shape="STEM" glyph="469" grade="0.788" ctx-grade="0.934" id="2389">
    <bounds x="677" y="766" w="2" h="70"/>
    <top x="677.5" y="766"/>
    <bottom x="677.5" y="835"/>
</stem>
```

## <a name="stem-top"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[stem](#stem)/top
Top point ([Point2D class])
### top.`x`
Abscissa (double)
### top.`y`
Ordinate (double)
## <a name="stem-bottom"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[stem](#stem)/bottom
Bottom point ([Point2D class])
### bottom.`x`
Abscissa (double)
### bottom.`y`
Ordinate (double)

## <a name="wedge"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/wedge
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

## <a name="wedge-l1"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[wedge](#wedge)/l1
Definition of wedge upper line 
## <a name="wedge-l2"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[inter-defs](#inter-defs)/[wedge](#wedge)/l2
Definition of wedge lower line

<!-- relations -->

## <a name="relations"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/relations
This is a wrapper for all relations in system SIG.

## <a name="relation"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/relation
Defines a (directed) edge in SIG graph.

Any `relation` contains an instance of a subclass of [Relation class] which further defines the 
type of relation.

Support relations add quality information (via a `grade` attribute, which is implicit in the 
definitions below).

children: 
[alter-head](#alter-head),
[augmentation](#augmentation),
[bar-connection](#bar-connection),
[bar-group](#bar-group),
[beam-head](#beam-head),
[beam-stem](#beam-stem),
[chord-arpeggiato](#chord-arpeggiato),
[chord-articulation](#chord-articulation),
[chord-dynamics](#chord-dynamics),
[chord-name](#chord-name-rel),
[chord-pedal](#chord-pedal),
[chord-sentence](#chord-sentence),
[chord-syllable](#chord-syllable),
[chord-tuplet](#chord-tuplet),
[chord-wedge](#chord-wedge),
[clef-key](#clef-key),
[dot-fermata](#dot-fermata),
[double-dot](#double-dot),
[ending-bar](#ending-bar),
[ending-sentence](#ending-sentence),
[exclusion](#exclusion),
[fermata-bar](#fermata-bar),
[fermata-chord](#fermata-chord),
[fermata-note](#fermata-note),
[flag-stem](#flag-stem),
[head-head](#head-head),
[head-stem](#head-stem),
[key-alters](#key-alters),
[marker-bar](#marker-bar),
[no-exclusion](#no-exclusion),
[repeat-dot-bar](#repeat-dot-bar),
[repeat-dot-pair](#repeat-dot-pair),
[slur-head](#slur-head),
[stem-alignment](#stem-alignment),
[time-top-bottom](#time-top-bottom)

### relation.`source`
Reference of source `Inter` instance.
### relation.`target`
Reference of target `Inter` instance.

## <a name="alter-head"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/alter-head
Support [AlterHeadRelation class] between an accidental alteration (sharp, flat, natural, 
double-sharp, double-flat) and a note head.

## <a name="augmentation"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/augmentation
Support [AugmentationRelation class] between an augmentation dot and the related note (head or rest)
instance

## <a name="bar-connection"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/bar-connection
Support [BarConnectionRelation class] between the source barline (in top staff) and the target 
barline (in bottom staff) that indicates a connection (via a concrete connector).

## <a name="bar-group"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/bar-group
Link [BarGroupRelation class] between two consecutive barlines in a bar group.

## <a name="beam-head"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/beam-head
Support [BeamHeadRelation class] between beams and heads of similar sizes: standard beams with 
standard heads and small beams with small heads.

## <a name="beam-stem"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/beam-stem
Support [BeamStemRelation class] based on connection between a `beam` inter and a `stem` inter.
### beam-stem.`beam-portion`
Tells whether the stem is on `LEFT`, `CENTER` or `RIGHT` portion of the beam.
## <a name="beam-extension-point"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/[beam-stem](#beam-stem)/extension-point
Defines the beam point ([Point2D class]) with maximum extension along the logical stem.
### extension-point.`x`
Abscissa (as a double) of extension point
### extension-point.`y`
Ordinate (as a double) of extension point

## <a name="chord-arpeggiato"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/chord-arpeggiato
Support [ChordArpeggiatoRelation class] between a (head) chord and an arpeggiato element.

## <a name="chord-articulation"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/chord-articulation
Support [ChordArticulationRelation class] between a chord and an articulation element.

## <a name="chord-dynamics"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/chord-dynamics
Support [ChordDynamicsRelation class] between a chord and a dynamics element.

## <a name="chord-name-rel"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/chord-name
Support [ChordNameRelation class] between a chord and an ornament.

## <a name="chord-ornament"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/chord-ornament
Support [ChordOrnamentRelation class] between a chord and a pedal item (either start or stop).

## <a name="chord-pedal"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/chord-pedal
Support [ChordPedalRelation class] between a chord and a pedal item (either start or stop).

## <a name="chord-sentence"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/chord-sentence
Support [ChordSentenceRelation class] between a chord and a sentence (direction).

## <a name="chord-syllable"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/chord-syllable
Support [ChordSyllableRelation class] between a chord and a lyric item (syllable).

## <a name="chord-tuplet"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/chord-tuplet
Support [ChordTupletRelation class] between a chord and a tuplet sign.

## <a name="chord-wedge"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/chord-wedge
Support [ChordWedgeRelation class] between a chord and a wedge (crescendo or diminuendo).
### chord-wedge.`side`
Tells which side of the wedge is considered: `LEFT` or `RIGHT`.

## <a name="clef-key"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/clef-key
In a staff header, a `Clef` followed by a compatible `Key` signature support each other via an
instance of [ClefKeyRelation class].

## <a name="dot-fermata"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/dot-fermata
Support [DotFermataRelation class] between a fermata dot and a fermata arc.

## <a name="double-dot"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/double-dot
Support [DoubleDotRelation class] between a second augmentation dot and a first augmentation dot 
(case of double dot augmentation).

## <a name="ending-bar"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/ending-bar
Support [EndingBarRelation class] between an ending side and a barline.

## <a name="ending-sentence"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/ending-sentence
Support [EndingSentenceRelation class] between an ending and its related text (such as "1." or "1,2").

## <a name="exclusion"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/exclusion
Negative relation that indicates [Exclusion class] between two possible interpretations.
### exclusion.`cause`
One of:

    OVERLAP      // physical overlap
    INCOMPATIBLE // some logical incompatibility

## <a name="fermata-bar"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/fermata-bar
Support [FermataBarRelation class] between a fermata and a barline.

## <a name="fermata-chord"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/fermata-chord
Support [FermataChordRelation class] between a fermata and a chord.

## <a name="fermata-note"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/fermata-note
Support [FermataNoteRelation class] between a fermata and a chord note member.

## <a name="flag-stem"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/flag-stem
Support [FlagStemRelation class] based on connection between a `flag` inter and a `stem` inter.

## <a name="flag-extension-point"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/[flag-stem](#flag-stem)/extension-point
Defines the flag point ([Point2D class]) with maximum extension along the logical stem.
Used to dynamically tell the kind of connection ([StemPortion class]):
`STEM_TOP`, `STEM_MIDDLE` or `STEM_BOTTOM`.

### extension-point.`x`
Abscissa (as a double) of extension point
### extension-point.`y`
Ordinate (as a double) of extension point

## <a name="head-head"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/head-head
Support [HeadHeadRelation class] between two `head` inters of the same kind (black, void, small) 
on a common `stem` inter.

## <a name="head-stem"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/head-stem
Support [HeadStemRelation class] based on connection between a note `head` inter and a `stem` inter.
### head-stem.`head-side`
Tells whether the stem is on `LEFT` or `RIGHT` side of the head.
## <a name="head-extension-point"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/[head-stem](#head-stem)/extension-point
Defines not the connection point but the point ([Point2D class]) with maximum extension along the 
logical stem (this allows to determine the precise stem portion of the connection).
### extension-point.`x`
Abscissa (as a double) of extension point
### extension-point.`y`
Ordinate (as a double) of extension point

## <a name="key-alters"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/key-alters
All alter signs within a `Key` signature support each other via [KeyAltersRelation class].

## <a name="marker-bar"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/marker-bar
A [MarkerBarRelation class] represents a relation between a [marker](#marker) and a [bar](#bar).

## <a name="no-exclusion"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/no-exclusion
Dummy support [NoExclusion class] to indicate that the source and target interpretations do not 
exclude one another.

## <a name="repeat-dot-bar"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/repeat-dot-bar
Support [RepeatDotBarRelation class] between a repeat dot and the related bar line.

## <a name="repeat-dot-pair"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/repeat-dot-pair
Support [RepeatDotPairRelation class] between two repeat dots in a vertical pair.

## <a name="slur-head"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/slur-head
Support [SlurHeadRelation class] between a slur and one of the two embraced note heads.
### slur-head.`side`
Tells which side of the slur is considered: `LEFT` or `RIGHT`.

## <a name="stem-alignment"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/stem-alignment
Support [StemAlignmentRelation class] telling that two stems are strongly aligned with each other 
(because they both derive from a larger root stem) and that they share the same time slot.

## <a name="time-top-bottom"></a>[sheet](#sheet)/[page](#page)/[system](#system)/[sig](#sig)/[relations](#relations)/[relation](#relation)/time-top-bottom
Support [TimeTopBottomRelation class] between a top number and a bottom number in a time signature.


<!-- glyph-index -->

## <a name="glyph-index"></a>[sheet](#sheet)/glyph-index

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
[glyph](#glyph)

## <a name="glyph"></a>[sheet](#sheet)/[glyph-index](#glyph-index)/glyph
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
[run-table](#run-table)

## <a name="run-table"></a>[sheet](#sheet)/[glyph-index](#glyph-index)/[glyph](#glyph)/run-table
This [RunTable class] describes the locations of glyph pixels, relative to glyph top left location.

The run-table orientation is rather meaningless for a glyph.
For storage size reason, we use a vertical table if the glyph is more high than wide, and a 
horizontal table otherwise.

See the general description of a run-table in [BINARY.xml](https://github.com/Audiveris/audiveris-v5/wiki/binary-xml).

___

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
