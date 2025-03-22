## DisplayView

A **DisplayView** is a class that encapsulates all the interfaces needed to map a view from a *vsum* to windows in a frontend.  

**Note:** This is not the same as a view from Vitruvius.

It consists of:
- a name
- a view-type name
- a [ContentSelector](#contentselector)
- a [ViewMapper](#viewmapper)
- a [DisplayContentMapper](#displaycontentmapper)
- an [Internal Selector](#internalselector)


## ContentSelector

A **ContentSelector** is responsible for selecting elements from a view that will later be mapped to displayable windows. Its main method, `applySelection`, takes a list of root objects (provided by a Vitruvius view) and a set of window identifiers, and returns a list of pre-mapped windows. Each pre-mapped window contains the necessary eObjects for display. 


```
fun applySelection(
    rootObjects: List<EObject>,
    windows: Set<String>
): List<PreMappedWindow<E>>
```

**Note**: We recommend you to check if for each window given now exists a premapped window.

## ViewMappper

## DisplayContentMapper

## InternalSelector

## Window

A **Window** represents a visual element to be rendered in the frontend. When you select a DisplayView to load, you will be provided with one or more Windows for display. The meaning of a Window can vary by DisplayView. For example:

- In the **SourceCodeDisplayView**, a window represents a Java file.
- In the **ClassDiagramView**, a window represents a package containing classes.

### PreMappedWindow

A **PreMappedWindow** contains the *EObjects* necessary to map the window along with its contents.

### SerializableWindow

A **SerializableWindow** holds string data that will be parsed and rendered by the frontend.