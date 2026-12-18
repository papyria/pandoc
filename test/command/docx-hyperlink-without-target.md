A hyperlink with neither an `r:id` nor a `w:anchor` keeps its text.
Word can save such a link when its target is lost.

```
% pandoc command/docx-hyperlink-without-target.docx -t native
^D
[ Para
    [ Str "See" , Space , Str "https://doi.org/10.1000/xyz." ]
]
```
