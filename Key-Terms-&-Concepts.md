## DisplayView

A **DisplayView** is a class that encapsulates all the interfaces needed to map a view from a *vsum* to windows in a frontend.  
**Note:** This is not the same as a view from Vitruvius.

## Window

A **Window** represents a visual element to be rendered in the frontend. When you select a DisplayView to load, you will be provided with one or more Windows for display. The meaning of a Window can vary by DisplayView. For example:

- In the **SourceCodeDisplayView**, a window represents a Java file.
- In the **ClassDiagramView**, a window represents a package containing classes.

### PreMappedWindow

A **PreMappedWindow** contains the *EObjects* necessary to map the window along with its contents.

### SerializableWindow

A **SerializableWindow** holds string data that will be parsed and rendered by the frontend.