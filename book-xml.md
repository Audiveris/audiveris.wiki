
___

# "book.xml" file of a project structure

This file represents the skeleton of a `Book` hierarchy.

The information is persisted as the *book.xml* part of any Audiveris project file and is kept in 
memory until the project (book) is closed.
This is why all information here consists only in virtual references (via their IDs) to `sheet` and
`page` entities that are not necessarily in memory.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<book software-version="5.0.0" software-build="c0fd325" path="D:\soft\audiveris-ng\data\examples\Dichterliebe01.pdf">
    <sheet number="1">
        <steps>LOAD BINARY SCALE GRID HEADERS STEM_SEEDS BEAMS LEDGERS HEADS STEMS REDUCTION CUE_BEAMS TEXTS MEASURES CHORDS CURVES SYMBOLS RHYTHMS LINKS PAGE</steps>
        <page id="1" movement-start="true" delta-measure-id="11"/>
    </sheet>
    <sheet number="2">
        <steps>LOAD BINARY SCALE GRID HEADERS STEM_SEEDS BEAMS LEDGERS HEADS STEMS REDUCTION CUE_BEAMS TEXTS MEASURES CHORDS CURVES SYMBOLS RHYTHMS LINKS PAGE</steps>
        <page id="1" delta-measure-id="15"/>
    </sheet>
    <score id="1">
        <logical-part id="1" staff-count="1" name="Voice"/>
        <logical-part id="2" staff-count="2" name="Piano"/>
        <page sheet-number="1" sheet-page-id="1"/>
        <page sheet-number="2" sheet-page-id="1"/>
    </score>
</book>
```

## <a name="book"></a>book
This is the global wrapping [Book class] element

### book.`software-version`
Specification version of Audiveris software that wrote this file, using `x.y.z` format.

### book.`software-build`
Build version of Audiveris

### book.`path`
Absolute path to book input image file.

### book.`alias`
Optional attribute giving a (short) alias for this book. 
For example we can use just the IMSLP ID for relevant files.

<!-- sheet -->

## <a name="sheet"></a>[book](#book)/sheet
A sheet stub ([SheetStub class]).
All sheet stubs elements appear in sequence, even if the corresponding sheet is invalid or has not
yet been processed.

### sheet.`number`
Sheet ID: rank within book (counted from 1).

### sheet.`invalid`
Presence of this `invalid` boolean attribute signals that the sheet represents no valid music.
This occurs mainly at beginning or end of a book, where sometimes sheets are left blank or contain 
just illustrations, and this is generally detected during the SCALE step.

## <a name="steps"></a>[book](#book)/[sheet](#sheet)/steps
Ordered list of steps already performed on this sheet.

## <a name="sheet-page"></a>[book](#book)/[sheet](#sheet)/page
Logical reference ([PageRef class]) to a [Page class] instance in its containing sheet.

### page.`id`
Page ID: rank (counted from 1) of this page within the sheet.

### page.`movement-start`
This optional boolean attribute indicates that the page is a movement start
(this can be automatically detected when its first system is indented).

### page.`delta-measure-id`
Increase of measure IDs during this page.

<!-- score -->

## <a name="score"></a>[book](#book)/score
A logical score (also known as movement) implemented by [Score class].

### score.`id`
Score ID: rank (counted from 1) of this score within the containing book.

## <a name="logical-part"></a>[book](#book)/[score](#score)/logical-part
Definition of a [LogicalPart class] within the score.
A score-level logical part will have a corresponding logical part in each of the score pages.

However, a page-level logical part may lack corresponding physical part in some systems of the page.
In that case, the exported MusicXML will contain "filling parts" (made of measures with a single
whole rest) for the missing physical parts.

### logical-part.`id`
Rank (counted from 1) of this logical part within score.

### logical-part.`staff-count`
Number of staves in this logical part.

### logical-part.`name`
Name assigned to this logical part.
If no part name has been OCR'ed or manually assigned, default names are generated as `Part_n`,
where `n` is the part rank within score.

## <a name="score-page"></a>[book](#book)/[score](#score)/page
Logical reference to a [PageRef class] from its containing score

### page.`sheet-number`
Rank (counted from 1) of the containing sheet within book.

### page.`sheet-page-id`
Rank (counted from 1) of this page within containing sheet.

___

<!-- External references to Audiveris classes -->

[Book class]:                   ../blob/master/src/main/org/audiveris/omr/sheet/Book.java
[Sheet class]:                  ../blob/master/src/main/org/audiveris/omr/sheet/Sheet.java
[SheetStub class]:              ../blob/master/src/main/org/audiveris/omr/sheet/SheetStub.java
[Page class]:                   ../blob/master/src/main/org/audiveris/omr/score/Page.java
[PageRef class]:                ../blob/master/src/main/org/audiveris/omr/score/PageRef.java
[Score class]:                  ../blob/master/src/main/org/audiveris/omr/score/Score.java
[LogicalPart class]:            ../blob/master/src/main/org/audiveris/omr/score/LogicalPart.java
