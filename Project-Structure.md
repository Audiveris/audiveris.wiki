
An Audiveris *project* gathers all OMR information related to a given *Book*, including the
contained *Sheet* instances.

This project can be stored to disk as a project file and reloaded later.
The project file is merely the result of the XML marshalling of a book and its sheets, so there
is no logical difference in the project structure in memory and on disk.

The internal project structure is specific to Audiveris software, but it is not opaque and is meant
for public access, either via Audiveris API or by direct extraction of project XML fragments.

Project structure will be further described below, following the concrete structure of a project
file.

## <a name="project-file"></a>Project file

An Audiveris project file (a file with a **".omr"** extension), dedicated to one `Book` hierarchy,
is nothing more than a **Zip** archive whose content can be easily browsed (and even modified --
*at your own risk!...*) via any Zip reader or editor.

Its structure is a sequence of 3 kinds of XML files as follows:

| File Name                              | Content                                  |
| :----------------------------------:   | :--------------------------------------- |
| [book.xml](./book-xml)                 | The skeleton of book hierarchy           |
| sheet#N/                               | Specific folder for sheet #N             |
| sheet#N/[BINARY.xml](./binary-xml)     | Run table of binarized image of sheet #N |
| sheet#N/HEAD_SPOTS.xml                 | Run table of head spots for sheet #N     |
| sheet#N/[sheet#N.xml](./sheet%23N-xml) | OMR details for sheet #N                 |

The `HEAD_SPOTS` run table is a temporary information carried over from `BEAMS` step to `HEADS`
step. It takes advantage of the image processing performed during the `BEAMS` step to provide the
image areas (spots) where black heads are likely to be recognized.
This data is discarded at end of `HEADS` step.

## <a name="memory-constraint"></a>Memory constraint

To be able to handle books with more than a few sheets, we keep book-related top data in memory,
while sheet "details" are loaded only when they are really needed.
In terms of Audiveris project file, this means that just the *book.xml* part is kept in memory,
while the various *sheet#N/BINARY.xml* and *sheet#N/sheet#N.xml* are loaded on demand.

So, the physical and logical containments are implemented as follows:
(see [Containers](./Main-Concepts#containers))

* A `Book` does not directly contain `Sheet`'s but only a sequence of **SheetStub**
instances (or Stub for short) with a one-to-one relationship between `SheetStub` and `Sheet`.
* In a similar manner, a `Score` actually contains **PageRef** instances which refer to `Page`'s.

In the following class diagram, physical entities are displayed in blue, and logical entities in
yellow.

[[https://github.com/Audiveris/docs/blob/master/images/Book.png|Book Model]]

On the left side, the "book.xml" artifact represents the content of the *book.xml* part within an
Audiveris project file, and is kept in memory.
Note that the `Score` and `PageRef` instances can exist only when GRID step has been reached on
(some sheets of) the book.

On the right side, the "sheet#N.xml" artifact represents one sheet (perhaps among others), pointed
to from *book.xml*, and is not necessarily in memory.

\[Just to avoid endless clashes with Java predefined `System` class, we have chosen `SystemInfo`
as the class name to represent a music **system**\]

```xsd
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">

  <xs:complexType name="book">
    <xs:annotation>
      <xs:documentation>
        <![CDATA[Class <code>Book</code> is the root class for handling a physical set of image input
files, resulting in one or several logical MusicXML scores.
<p>
A book instance generally corresponds to an input file containing one or several images, each
image resulting in a separate {@link Sheet} instance.
<p>
A sheet generally contains one or several systems.
An indented system (sometimes prefixed by part names) usually indicates a new movement.
Such indented system may appear in the middle of a sheet, thus (logical) movement frontiers do
not always match (physical) sheet frontiers.
<p>
A (super-) book may also contain (sub-) books to recursively gather a sequence of input files.
<p>
<img src="doc-files/Book-Detail.png" alt="Book details UML">]]>
      </xs:documentation>
    </xs:annotation>
  </xs:complexType>
</xs:schema>
```
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">

  <xs:complexType name="book">
    <xs:annotation>
      <xs:documentation>
        <![CDATA[Class <code>Book</code> is the root class for handling a physical set of image input
files, resulting in one or several logical MusicXML scores.
<p>
A book instance generally corresponds to an input file containing one or several images, each
image resulting in a separate {@link Sheet} instance.
<p>
A sheet generally contains one or several systems.
An indented system (sometimes prefixed by part names) usually indicates a new movement.
Such indented system may appear in the middle of a sheet, thus (logical) movement frontiers do
not always match (physical) sheet frontiers.
<p>
A (super-) book may also contain (sub-) books to recursively gather a sequence of input files.
<p>
<img src="doc-files/Book-Detail.png" alt="Book details UML">]]>
      </xs:documentation>
    </xs:annotation>
  </xs:complexType>
</xs:schema>
```

HTML: [html](https://github.com/Audiveris/audiveris/wiki/test.html)
XSD: [xsd](https://github.com/Audiveris/audiveris/wiki/test.xsd)
