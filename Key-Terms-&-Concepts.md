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

A ViewMapper is responsible for mapping EObjects to Java Objects and vice versa. It has an generic type, that determines what Java Class the EObjects will be mapped to. 
For example:
- ClassDiagramView: UmlDiagram.java
- ClassTableView: TableDTO.java

### Find out which Windows exist

The method `mapViewToWindows` is given root objects from a Vitruvius View and decides which windows could be mapped from those eobjects.
This method also decides the context of a window for views using this view mapper (see [Window](#window)).

```
fun mapViewToWindows(rootObjects: List<EObject>): Set<String>
```


### Map the windows to Java Objects

The method `mapEObjectsToWindowsContent` takes a list of premapped windows, which were created by a [ContentSelector](#contentselector) and now maps each premapped window to a window containing java objects. 

The usual process is:
- creating a list of windows
- looping through the premapped windows
- mapping the needed eobjects for this window to an instance of the generic type
- adding the window to the window list
- return the windows

```
fun mapEObjectsToWindowsContent(preMappedWindows: List<PreMappedWindow<E>>): List<Window<E>>
```


### Editing

Editing is done by the method `mapWindowsToEObjectsAndApplyChangesToEObjects`. It is given a list of premapped windows, which represent the current state of the view and normal windows, which represent the state of edited windows by the frontend. The methods task is, to map the windows back, determine valid changes and applying it to premapped windows. The changes should only be applied to eobjects contained by premapped windows as those come from a Vitruvius View. Those changes will then be tracked by the Vitruivus **StateBasedChangeResolutionStrategy**.

Note: To be able to map back the windows correctly, always give uuid's for objects that should later be mapped back. Use the resource of an eobject to determine its resource id and give this uuid to the object.

```
 fun mapWindowsToEObjectsAndApplyChangesToEObjects(
        preMappedWindows: List<PreMappedWindow<E>>,
        windows: List<Window<E>>,
    ): List<EObject>
```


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