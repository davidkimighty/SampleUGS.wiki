<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#baseline-ui">Baseline UI</a>
        <ol>
            <li><a href="#baseui">BaseUI</a></li>
            <li><a href="#interactableui">InteractableUI</a></li>
        </ol>
    </li>
  </ol>
</details>

<br />

# Baseline UI

## BaseUI Class
Namespace: CollieMollie.UI\
Assembly: CollieMollie.UI
```
[DefaultExecutionOrder(-100)]
public abstract BaseUI : MonoBehaviour
```

### Events
#### BaseUI.OnDefault Event
```
public event Action<UIEventArgs> OnDefault
```

#### BaseUI.OnInteractive Event
```
public event Action<UIEventArgs> OnInteractive
```

#### BaseUI.OnNonInteractive Event
```
public event Action<UIEventArgs> OnNonInteractive
```

#### BaseUI.OnShow Event
```
public event Action<UIEventArgs> OnShow
```

#### BaseUI.OnHide Event
```
public event Action<UIEventArgs> OnHide
```

### Properties
#### BaseUI.IsVisible Property
Returns a bool value whether the UI is visible or not.
```
public bool IsVisible { get; }
```

#### BaseUI.IsInteractable Property
Whether the UI interacts with the pointer input returns a bool value.\
Note that this value just stops the UI features from executing, not the Unity pointer input itself.
```
public bool IsInteractable { get; }
```

### Methods
#### BaseUI.ChangeState Method
Changes the states of the UIs that are referenced.\
Supported UI states (State.Default, State.Interactive, State.NonInteractive, State.Show, State.Hide).
```
public virtual void ChangeState (State state, bool playAudio = true, bool invokeEvent = true)
```

** [ Parameters ]**\
`state` enum\
The `BaseUI.State` is to be changed.

`playAudio` bool\
Whether to play audio during the state change.

`invokeEvent` bool\
Whether to invoke an event on state change.

**[ Returns ]**\
`void`

<br />

## InteractableUI Class
Namespace: CollieMollie.UI\
Assembly: CollieMollie.UI
```
[DefaultExecutionOrder(-100)]
public abstract InteractableUI : BaseUI, IPointerEnterHandler, IPointerExitHandler, IPointerDownHandler, IPointerUpHandler,
IPointerClickHandler, IBeginDragHandler, IDragHandler, IEndDragHandler
```

### Events
#### InteractableUI.OnHovered Event
Fires once when the UI is hovered.
```
public event Action<UIEventArgs> OnHovered
```

#### InteractableUI.OnPressed Event
Fires once when the UI is pressed.
```
public event Action<UIEventArgs> OnPressed
```

#### InteractableUI.OnSelected Event
Fires once when the UI is selected.
```
public event Action<UIEventArgs> OnSelected
```

#### InteractableUI.OnBeginDrag Event
Fires once when the UI begins dragging.
```
public event Action<UIEventArgs> OnBeginDrag
```

#### InteractableUI.OnDrag Event
Fires every frame when the UI is being dragged.
```
public event Action<UIEventArgs> OnDrag
```

#### InteractableUI.OnEndDrag Event
Fires once when the UI ends dragging.
```
public event Action<UIEventArgs> OnEndDrag
```

### Properties
#### InteractableUI.IsHovering Property
Returns whether the UI is hovered.
```
public bool IsHovering { get; }
```

#### InteractableUI.IsPressed Property
Returns whether the UI is pressed.
```
public bool IsPressed { get; }
```

#### InteractableUI.IsSelected Property
Returns whether the UI is selected.
```
public bool IsSelected { get; }
```

#### InteractableUI.IsDragging Property
Returns whether the UI is being dragged.
```
public bool IsDragging { get; }
```

### Methods
#### BaseUI.ChangeState Method
Changes the states of the UIs that are referenced.\
Supported UI states are all of the base states + interaction states (State.Hovered, State.Pressed, State.Selected).
```
public override void ChangeState (State state, bool playAudio = true, bool invokeEvent = true)
```

**[ Parameters ]**\
`state` enum\
The `BaseUI.State` is to be changed.

`playAudio` bool\
Whether to play audio during the state change.

`invokeEvent` bool\
Whether to invoke an event on state change.

**[ Returns ]**\
`void`