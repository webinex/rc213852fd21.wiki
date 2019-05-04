## TODO  
Make decision about nested structure (key resolution)

## Actors
**SourceResolver**  
&#8195;&#8195;
Returns Streams of localization source  

**DictionaryResolver**  
&#8195;&#8195;
Based on source resolver streams, creates node tree  
&#8195;&#8195;
Such as creates node tree from yaml file

**SourceParser**  
&#8195;&#8195;
Creates tree

**SourceMerger**  
&#8195;&#8195;
Merges source trees

**Flatter**  
&#8195;&#8195;
Flattens source tree
