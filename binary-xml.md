
___

#"BINARY.xml" file of a project structure

TODO: the [FooBar class] links don't work yet.

This file is nothing more than the XML-marshalling of the run-table that represents the binarized
image of sheet #N.

Even though sheet binary tables are chosen to use only `VERTICAL` orientation, this 
documentation applies to any run-table, including for example the run-table that defines a `Glyph`
image.

Remark: Using XML format to save an image may sound an overkill in terms of size, but this file is 
compressed at about 90% within a zip project file, and turns out to be really small
(in fact it is slightly smaller than the initial `.png` or `.pdf` image file!)

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<run-table orientation="VERTICAL" width="2491" height="3513">
    ...
    <runs></runs>
    ...
    <runs>0 3074 4 89 2 2 3</runs>
    <runs>0 3073 6 81 22</runs>
    <runs>0 2583 1 488 8 71 37</runs>
    <runs>0 2581 7 483 4 3 4 62 47</runs>
    <runs>0 2108 2 470 9 90 6 293 19 71 6 6 3 56 55</runs>
    ...
</run-table>
```

##<a name="run-table"></a>run-table
Wrapping element for the binary [RunTable class].

###run-table.`orientation`
Could be either `HORIZONTAL` or `VERTICAL` for a run table, to indicate the orientation of runs.
(Here for sheet binary table, we always use `VERTICAL`)

###run-table.`width`
Image width, in pixels

###run-table.`height`
Image height, in pixels

###<a name="runs"></a>[run-table](#run-table)/runs
This element defines a sequence of runs

For `VERTICAL` orientation, it's a column of runs.
First sequence is for abscissa offset 0, second sequence is for abscissa offset 1, etc, until last
abscissa offset in table width.

For `HORIZONTAL` orientation, it would be a row of runs, with  first sequence for ordinate offset 0,
etc.

Any sequence alternates run of foreground (black) pixels and run of background (white) pixels, etc.
It is encoded using *Run Length Encoding* ( **RLE** ) as follows:

1. length of black run
2. length of white run
3. length of black run  
...

First run is considered to be black. If the sequence actually begins with a white run, we
prepend a dummy zero-length black run.

The number of runs is always an odd number (we stop at last black run).

No run length can be zero, except for the case of the dummy initial black run described above.

####Sequence examples:

* `<runs></runs>`: An empty sequence represents an image column (or row) with no black pixel at all.

* `<runs>0 3074 4 89 2 2 3</runs>`:
    1. dummy initial black run of 0 pixels, 
    2. then white run of 3074 pixels, 
    3. then black run of 4 pixels, 
    4. then white run of 89 pixels, 
    5. then black run of 2 pixels, 
    6. then white run of 2 pixels, 
    7. then black run of 3 pixels,  
    \[then no other black pixel until image bound\].

___

<!-- External references to Audiveris classes -->

<!-- TBD = https://github.com/Audiveris/audiveris-v5/src/org/audiveris (or similar) -->

[RunTable class]:                   [TBD/omr/run/RunTable.java]
