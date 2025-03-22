This page outlines the steps required to create a new view in our system. Follow these instructions carefully to ensure that your new view is properly set up and integrated with the necessary components.

---

## Step 1: Create a New DisplayView

Create a new class that implements the **DisplayView** interface. During this process, you will:

- **Choose a Unique Name:**  
  Ensure the name does not duplicate an existing view.
- **Specify the ViewType:**  
  Assign a ViewType that matches an existing type on your Vitruvius-Server. This is done by setting the viewTypeName property to the name of a viewType that exists in the backend.

---

## Step 2: Choose the Internal Selector

The **internal selector** is responsible for applying a selection to the root objects that the view, loaded from the ViewType, should contain. You can either:

- Use an existing Selector, or  
- Create a new Selector if none meets your needs.


```
class AllSelector : Selector {
    override fun applySelection(viewSelector: ViewSelector) {
        viewSelector.selectableElements.forEach{ viewSelector.setSelected(it, true)}
    }
}
```




## Step 3: Choose the DisplayContentMapper

Decide on the **DisplayContentMapper** to use for your view. This mapper's role is to determine how your mapped eObjects will be represented in Theia. Keep in mind:

- A **DisplayContentMapper** should have a corresponding visualizer on the frontend.
- The name of the content mapper must be the same as the visualizer name in the frontend.

---

## Step 4: Create a New Content Selector

Develop a new class that extends the **ContentSelector** interface. The purpose of the Content Selector is to determine which eObjects are necessary for each window to be mapped correctly.

```
 override fun applySelection(rootObjects: List<EObject>, windows: Set<String>): List<PreMappedWindow<UmlDiagram>> {
        val mutablePreMappedWindows = ContentSelector.createMutablePreMappedWindows(windows)
        for (rootObject in rootObjects) {
            if(windows.contains(rootObject.name)){ //The window is selected
                mutablePreMappedWindows.find { it.name == rootObject.name }?.addEObject(rootObject) //I want this EObject for my mapper
            }
        }
        return mutablePreMappedWindows.map { it.toPreMappedWindow() }
    }
```

Note that you can select every EObject you want, not only RootObjects like in the internal selector.


---

## Step 5: Create a New ViewMapper

Implement a new class that extends the **ViewMapper** interface. The **ViewMapper** is responsible for:

- Mapping the eObjects selected by the Content Selector to Java objects.
- Preparing these Java objects so they can be further processed by the DisplayContentMapper.

---

## Step 6: Register the DisplayView in Your View Container

Finally, register the newly created **DisplayView** in your view container. This step ensures that your new view becomes an accessible and integrated part of the system.

---

By following these steps, you will have successfully created and integrated a new view into the system. If you encounter any issues during this process, please refer to our troubleshooting guide or contact the development team for assistance.