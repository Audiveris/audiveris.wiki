#Main Concepts

This document presents the main concepts used throughout Audiveris application.

It is a work in progress which can still be modified or extended as new concrete needs appear.

The same data model is used both in memory and on disk in an Audiveris project file:

* On disk, by definition, are only the so-called "persistent" entities (and flagged as such in code),
* In memory, on top of the loaded persistent entities, are additional "transient" entities such as
cached duplications or other informations that are not worth to persist beyond current processing
step.


As much as possible the topics are presented in a progressive and rather logical way, and linked
with the most relevant Java classes in Audiveris code.

To jump directly to any specific topic, the reader can use the following index,
sorted in alphabetical order:

* -- TODO: fill index --



##<a name="glyph"></a>Glyph

A glyph ([Glyph class]) is nothing more than a set of foreground (black) pixels, precisely located
in a sheet image.

It carries no shape.

It is not related to a staff.
It does not even belong to a system. 
The reason is there is no safe way to assign a glyph located in the "gutter" between two systems or
two staves: does it belong to the upper or the lower system/staff?

These restrictions on glyphs don't apply to glyph *interpretations*.

##<a name="sample"></a>Sample

A sample ([Sample class]) is a `Glyph` augmented by `shape` and scale informations. 
It is meant only to store concrete training samples to be used later for training the glyph
classifier (implemented as a neural network).

##<a name="inter"></a>Inter

An interpretation, or `inter` for short, (implemented by [Inter class]) is precisely meant to 
formalize any reasonable interpretation of a glyph.

There may be several reasonable interpretations for a given glyph and, in many cases, OMR cannot 
immediately decide on the right interpretation, if any, among these mutually exclusive
interpretations.
This decision will then be postponed until later down in the OMR process, when additional 
information (such as other `inter` instances located nearby) gets available and helps clarify the 
configuration.

As opposed to a `glyph`, an `inter` belongs to a `system` and is often related to a `staff`.

It carries a `shape` and a quality `grade` in (0..1) range, kind of a probability of the 
interpretation to be correct.
This grade is an inter *intrinsic* grade, only based on the glyph at hand in isolation.

Later, the `inter` will generally be assigned a *contextual* grade, based on the inter grade and the
supporting relations with other inter instances nearby.


##<a name="relation"></a>Relation

A `Relation` ([Relation class]) defines a relation between a *source* [Inter class] instance and 
a (different) *target* [Inter class] instance.

There are 3 kinds of relation:

* **Negative** relation

    It tells that the two interpretations (the two `Inter` instances) cannot coexist in the final 
    configuration. So at least one of them will disappear at the next SIG reduction.

    This relation is implemented by an `Exclusion` instance which carries a `Cause` information:

    * `OVERLAP`  
    Two interpretations that physically overlap ( *and do not explicitly support each other* ) are
    considered as mutually exclusive.  
    For example we may have found several possible interpretations for a clef at the beginning of a 
    staff: these `ClefInter` instances will be mutually linked by an `OVERLAP` exclusion.

    * `INCOMPATIBLE`  
    For some other reason than overlap, two interpretations may not be compatible.  
    Keeping the same example of staff header, a clef interpretation may not be compatible with a
    certain key-signature interpretation located right after the clef and thus linked by an 
    `INCOMPATIBLE` exclusion.  
    Another example is the case of a note head interpretation located on the "wrong" side of a stem
    interpretation.

* **Neutral** relation

    The only case of such neutral relation is the `bar-group` relation that ties two close 
consecutive barlines, making them part of the same beam group.

* **Positive** relation

    In a positive relation, the two linked interpretations support each other.  

    A typical example is a black head interpretation and a stem interpretation nearby with a 
    suitable connection between them.  
    This is implemented by a `head-stem` relation (an instance of [HeadStemRelation class]), whose 
    `grade` formalizes the connection quality.  
    The HeadStemRelation class predefines a ratio for source (head) support and a ratio for target 
    (stem) support.
    Source and target ratios, combined with actual relation grade, increase the contextual grade of
    their respective `Inter` instance.  

    Doing so, even  rather low-quality interpretations, when well combined through supporting 
    relations, may end up with acceptable contextual quality.

    The `no-exclusion` relation ([NoExclusion class]) is a special supporting relation with 
    predefined ratios set to 0.
    Its purpose is simply to tell that the source and target interpretations do not exclude one
    another ( *although they may physically overlap* ).  
    *Mirrored* heads is a typical example using such `no-exclusion`:
    A physical note head with one stem on bottom left corner and another stem on top right corner, 
    will give birth to two separate (but "mirrored") `Head` inter instances, each linked to its 
    own `Stem`.
    In that case, each `Stem` instance with have a `head-stem` relation with its "own" `Head` and
    also a `no-exclusion` relation with the other `Head`.


##<a name="sig"></a>SIG

A **Symbol Interpretation Graph** (SIG), implemented by [SIGraph class], is simply a graph with 
[Inter class] instances as vertices and [Relation class] instances as edges.

This `sig` plays the central role in Audiveris V5.
Its main purpose is to formalize and manage the mutual exclusions and the supporting relations 
within a population of candidate interpretations.

There is one `sig` per system, and at some points in OMR pipeline (typically the `REDUCTION` step
and the `RHYTHMS` step), the `sig` is *reduced* so that no exclusion remains in its graph.


##<a name="containers"></a>Containers

###<a name="physical-containment"></a>Physical containment: Book and Sheet

An image file fed into OMR software contains one or several images.
Typically PDF and TIFF formats support the notion of multi-image files while, for example, JPEG or
PNG formats can deal only with single-image files.

For Audiveris, this physical containment is modeled as one [Book class] instance (corresponding to
the input file) which contains a sequence of one or several [Sheet class] instances (one sheet 
corresponding to one image).

A (super-) `Book` instance could recursively contain (sub-) `Book` instances.

###<a name="logical-containment"></a>Logical containment: Score and Page

At the sheet level, staves are gathered into systems, and a given sheet generally contains several
systems.

A system may be left-indented with respect to the other systems in the sheet, to indicate the
beginning of a movement.
A non-indented system is assumed to belong to the same movement as the previous system (located
just above in current sheet or at the end of the previous sheet).

In Audiveris, this logical containment is modeled as one instance of [Score class] per movement 
(since "Score" is the word used by MusicXML), the score containing a sequence of one or several
[Page class] instances.
Generally, there is exactly one page per sheet, except when an indented system occurs in the middle
of the sheet, thus beginning a new page within the same sheet.

Several `Score` instances could be gathered into one instance of **Opus**.


##<a name="ids"></a>IDs

Unless explicitly stated otherwise, an entity ID is an integer representing the rank, *always 
starting from 1*, within the containing object.
Hence in Java pseudo-code, `ID == container.indexOf(entity) + 1`

| Entity                |Direct container| ID from      |        comments          |
| :-------------------: | :------------: | :----------: | :----------------------: |
| `Sheet` (`SheetStub`) | `Book`                        ||
| `System`              | `Sheet`                       ||
| `Part`                | `System`                      ||
| `Page`                | `Sheet`                       ||
| `Score`               | `Book`                        || and `Opus` if used       |
| `Slot`                | `MeasureStack`                ||
| `Voice`               | `Measure`                     || Nota: may be renamed     |
| `Staff`               | `System`       | `Sheet`       | staves are detected before systems|
| `MeasureStack`        | `System`       | `Page`        | measures restart from 1 at `Page` break |
| `BeamGroup`           | `Measure`      |`MeasureStack` |                          |
| `Glyph`               | `Sheet`                       || scope shared with `Inter`|
| `Inter`               | `Sig`          | `Sheet`       | scope shared with `Glyph`|


##<a name="project-file"></a>Project file

An Audiveris project file (a file with a **".omr"** extension, dedicated to one `Book`) is nothing
more than a Zip archive whose content can be easily browsed (and even modified at your own risk...) 
with any Zip editor.

Its structure is merely a sequence of XML files as follows:

    book.xml                // Skeleton of book hierarchy

    sheet#1                 // Specific folder for sheet #1
    sheet#1/BINARY.xml          // Run table of binarized image of sheet #1
    sheet#1/sheet#1.xml         // OMR details of sheet #1
        ...
    sheet#N/                // Specific folder for sheet #N
    sheet#N/BINARY.xml          // Run table of binarized image of sheet #N
    sheet#N/sheet#N.xml         // OMR details of sheet #N



##<a name="memory-constraint"></a>Memory constraint

To be able to handle books with more than a few sheets, we keep book-related top data in memory, 
while sheet "details" are loaded into memory only when they are really needed.
In terms of Audiveris project file, this means that just the *book.xml* part is kept in memory, 
while the various *sheet#N.xml* are loaded on demand.

So, the physical and logical containments presented above are implemented as follows:

* A `Book` does not directly contain `Sheet`'s but only a sequence of **SheetStub** 
instances (or Stub for short) with a one-to-one relationship between `SheetStub` and `Sheet`. 
* In a similar manner, a `Score` actually contains `PageRef`'s which refer to `Page`'s.

In the following class diagram, physical entities are displayed in blue, and logical entities in 
yellow.

![Book model](/images/Book.png "book model")

On the left side, the "book.xml" artifact represents the content of the *book.xml* part within an 
Audiveris project file, and is kept in memory.
Note that the `Score` and `PageRef` instances can exist only when GRID step has been reached on 
(some sheets of) the book.

On the right side, the "sheet#N.xml" artifact represents one sheet (perhaps among others), pointed 
to from *book.xml*, and is not necessarily in memory.

\[Just to avoid endless clashes with Java predefined `System` class, we have chosen `SystemInfo`
as the class name to represent a music **system**\]



##<a name="steps"></a>Sheet processing steps

Audiveris OMR processes each sheet in a pipeline manner. As of this writing, the pipeline is made of
20 steps as follows:

    LOAD       : Load the sheet (gray) picture
    BINARY     : Binarize the sheet picture
    SCALE      : Compute sheet line thickness, interline, beam thickness
    GRID       : Retrieve staff lines, barlines, systems & parts
    HEADERS    : Retrieve Clef-Key-Time systems headers
    STEM_SEEDS : Retrieve stem thickness & seeds for stems
    BEAMS      : Retrieve beams
    LEDGERS    : Retrieve ledgers
    HEADS      : Retrieve note heads & whole notes
    STEMS      : Build stems connected to heads & beams
    REDUCTION  : Reduce structures of heads, stems & beams
    CUE_BEAMS  : Retrieve cue beams
    TEXTS      : Call OCR on textual items
    MEASURES   : Retrieve raw measures from groups of bar lines
    CHORDS     : Gather notes heads into chords
    CURVES     : Retrieve slurs, wedges & endings
    SYMBOLS    : Retrieve fixed-shape symbols
    RHYTHMS    : Handle rhythms within measures
    LINKS      : Link symbols
    PAGE       : Connect systems within page

Pages connection within score takes place at Book/Score level when the relevant valid sheets have 
reached their PAGE step.

[[Pipeline model](/images/Pipeline.png "pipeline model")

The diagram above depicts the typical life cycle of an Audiveris project:

1. Project is created from an input images file, with as many stubs as there are images in input file.
2. LOAD step attempts to load image #N from the input file
3. BINARY step binarizes the image to black & white and can save the result into BINARY.xml.
From that point on, the binary table is used as the original reference.
4. Any other sheet processing step of the pipeline builds upon the results on the previous step. 
If so desired, current sheet data can be saved on disk at successful end of step, for later reload.

Remarks:

* As of this writing, there is no easy way to move OMR one step backward, i.e. cancel step S and get
back to step S-1. 
This would be possible at the cost of implementing some kind of "transactional" approach.  
    * Today we can restart from either the initial image (read from input file) or from the binary 
    table (read from project file) and then run sheet until step S-1.  
    * We can also save data at end of step S-1, and reload from the saved project file.


* From OMR point of view, the smallest processing increment is to run a given step on a given 
sheet. But there are convenient ways to process, for example:
    * all steps for a given sheet,
    * a given step for all book sheets, 
    * all steps for all book sheets.  

* Scheduling is always a compromise between elapse time and limitation of CPU and memory resources.
    * Sheets can be processed sequentially or in parallel,
    * Within certain steps, systems can be processed in parallel if so desired.

* Any external program can read the project data it needs, provided that OMR has reached a stable 
status (read: no step is in progress).
    * An example is to make GRID data available (staves, barlines, parts, systems) with precise 
    location in original image for easy online tracking. 
    * Another example is to export a given movement (score) of a book into a MusicXML file or 
    on-the-fly as a data stream to a sequencer.

___


<!-- External references to javadoc items within Audiveris classes-->

[Book class]:                   [TBD/omr/sheet/Book.html]
[Glyph class]:                  [TBD/omr/glyph/Glyph.html]
[Sheet class]:                  [TBD/omr/sheet/Sheet.html]
[Score class]:                  [TBD/omr/score/Score.html]
[Page class]:                   [TBD/omr/score/Page.html]
[HeadStemRelation class]:       [TBD/omr/sig/relation/HeadStemRelation.html]
[NoExclusion class]:            [TBD/omr/sig/relation/NoExclusion.html]
[Relation class]:               [TBD/omr/sig/relation/Relation.html]
[Inter class]:                  [TBD/omr/sig/inter/Inter.html]
[SIGraph class]:                [TBD/omr/sig/SIGraph.html]
[Sample class]:                 [TBD/omr/classifier/Sample.html]
