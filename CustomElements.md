# Custom Elements
Before attempting to create custom elements, it is recommended to read all of the `GUIElement` [documentation](https://github.com/LikeableJuniper/pygame_utils/wiki/Documentation).

## Shortcut
If you're too lazy to go through the code and the explanations step by step you can copy this working custom element and modify it to fit your needs:
```python
from dataclasses import dataclass
from typing import override

import pygame as pg
from pygame_utils_likeablejuniper.core.element import GUIElement
from pygame_utils_likeablejuniper import Container, HorizontalLayout
from pygame_utils_likeablejuniper.style.style import Style

pg.init()
screen = pg.display.set_mode((800, 600))
clock = pg.time.Clock()

@dataclass
class CustomElementStyle(Style):
    outline_color: pg.typing.ColorLike | None = None

@dataclass
class CompleteCustomElementStyle(Style):
    outline_color: pg.typing.ColorLike

    def apply(self, target: 'CustomElement | None' = None):
        if target:
            target.update_style(self)
        else:
            CustomElement.default_style = self

class CustomElement(GUIElement[CustomElementStyle, CompleteCustomElementStyle]):
    default_style: CompleteCustomElementStyle = CompleteCustomElementStyle(outline_color=(255, 0, 0))

    def __init__(self, rect, style: CustomElementStyle | None = None):
        super().__init__(rect, style=style, base_style=CustomElement.default_style)
    
    @override
    def draw(self, screen):
        super().draw(screen)
        pg.draw.rect(screen, self.style.outline_color, self.rect, 2)

container = Container([10, 10, 780, 580], layout=HorizontalLayout())

custom_element1 = CustomElement([0, 0, 300, 50])
container.add(custom_element1)

custom_element2 = CustomElement([0, 0, 300, 50], style=CustomElementStyle(outline_color=(0, 255, 0)))
container.add(custom_element2)

playing = True
while playing:
    for event in pg.event.get():
        if event.type == pg.QUIT:
            playing = False

    container.update(pg.event.get(), clock.tick(60))
    container.draw(screen)
    pg.display.flip()
```

This code defines a custom element which is just a generic `GUIElement` with an added outline. If you want something more complex with actual logic, it's recommended to read this documentation before trying anything, as the `update` and `_rerender` methods can be quite tricky.

## Creating Custom Elements with GUIElement

Custom GUI elements are created by extending the base `GUIElement` class and then customizing the parts of its behavior that your element needs.

A typical custom element consists of four main pieces:

- A subclass of `GUIElement`.
- One or more style classes describing the element's appearance.
- A constructor and declaration that connects those styles to `GUIElement`.
- Overrides for behavior such as `draw()` and `update()`.

This guide walks through those pieces in the order you would typically implement them.

### Extend GUIElement

Start by importing the base class and creating a subclass.

```python
from pygame_utils_likeablejuniper.core.element import GUIElement


class CustomElement(GUIElement):
    pass
```

At this point, `CustomElement` is already a GUI element and inherits the behavior provided by `GUIElement`.

The purpose of subclassing is to add behavior specific to your element without having to reimplement the functionality that `GUIElement` already provides, like `hovered` or `enabled`.

For example, if you are creating a progress bar, image widget, or custom control, the custom behavior belongs in the subclass.

### Define the element's styles

If your element has visual properties that should be configurable, define a style class for them.

Styles extend the library's `Style` class:
```python
from dataclasses import dataclass

from pygame_utils_likeablejuniper.style.style import Style


@dataclass
class CustomElementStyle(Style):
    outline_color: pg.typing.ColorLike | None = None
```

The style should contain the properties that control the appearance of your custom element. All properties should have `| None` in their type and have a default `= None` value. This will let you create style instances with just the properties you want to change.

For example, a more complex element might have:

```python
@dataclass
class CustomElementStyle(Style):
    background_color: pg.typing.ColorLike | None = None
    outline_color: pg.typing.ColorLike | None = None
    outline_width: int | None = None
```

Keeping these values in a style class means they can be configured independently of the element's behavior.

Note that when you supply a style which has the `background_color` or `border` (with the corresponding `Border` class from this package as type) properties, those properties are automatically applied and drawn, as they are already checked for in `GUIElement`. Despite a `border` property already being defined in `GUIElement`, we will use the very similar and simple `outline_color` property here, to showcase using custom styles.

### Define the complete style

Custom elements also need a complete style containing the values that should exist after style resolution. This class is usually identical to the base class, except that now all properties should not have `| None` in their type and should not be optional.

Define a second style class for those required values:

```python
@dataclass
class CompleteCustomElementStyle(Style):
    outline_color: pg.typing.ColorLike
```

The difference between the two classes is important:

`CustomElementStyle` describes values that can be supplied when configuring an element.
`CompleteCustomElementStyle` describes the fully resolved style that the element can rely on while running.

For example, `outline_color` is optional in `CustomElementStyle`:

```python
outline_color: pg.typing.ColorLike | None = None
```

but required in `CompleteCustomElementStyle`:

```python
outline_color: pg.typing.ColorLike
```

This allows the element to have a default value while still allowing users to override it.

### Add the styles to the GUIElement generic parameters

Once the styles exist, associate them with the custom element.

```python
class CustomElement(GUIElement[CustomElementStyle, CompleteCustomElementStyle]):
    pass
```

The two generic parameters tell `GUIElement` which styles belong to the element.

This is the point where the style system becomes part of the custom element's type.

From this point onward, the element can use the style machinery provided by `GUIElement` with these specific style types.

### Provide a default style

Define the default appearance of the element on the class itself.

```python
class CustomElement(GUIElement[CustomElementStyle, CompleteCustomElementStyle]):
    default_style = CompleteCustomElementStyle(outline_color=(255, 0, 0))
```

The default style is used when an instance does not provide its own style.

This allows:

```python
element = CustomElement([0, 0, 300, 50])
```

to have a valid, complete style without requiring the caller to specify every property.

### Connect the style to the constructor

The constructor should accept the custom style and pass it to the base `GUIElement` constructor.

```python
def __init__(self, rect, style: CustomElementStyle | None = None):
    super().__init__(rect, style=style, base_style=CustomElement.default_style)
```

There are two important values being passed here.

`style` in the child constructor parameters

and `style=style` in the base constructor.

This is the optional style supplied by the caller which gets resolved against the elements base style inside the `GUIElement` constructor.

After initialization, the custom element can use the resolved style through `self.style`.

### Override draw() to add custom rendering

Once the element's structure and styling are defined, implement its visual appearance.

`GUIElement` provides `draw()`, which can be overridden:

```python
from typing import override

class CustomElement:
    ...
    @override
    def draw(self, screen):
        super().draw(screen)
        pg.draw.rect(screen, self.style.outline_color, self.rect, 2)
```

The first thing to decide when overriding `draw()` is whether you still want the base element's drawing behavior. This is the part that automatically draws `background_color` and `border`, should these properties exist on your style.

If you do, call:

```python
super().draw(screen)
```

__before__ your custom drawing. If you call it after your drawing and you have a `background_color` set, it will cover all content you drew inside the element.

For example:

```python
@override
def draw(self, screen):
    super().draw(screen)

    # Custom drawing
    pg.draw.rect(screen, self.style.outline_color, self.rect, 2)
```

This extends the existing drawing behavior.

Alternatively, if your custom element completely replaces the base rendering, you can omit the call to `super().draw()`:

```python
@override
def draw(self, screen):
    # no super().draw()
    pg.draw.rect(screen, self.style.outline_color, self.rect)
```

This would only mean you have to implement `background_color` and `border` yourself, nothing else will change.

When drawing, you may rely fully on the style in `self.style`, as the conditional styles are automatically merged into that instance variable if you call `update()` correctly.

### Override update() for custom behavior

Drawing controls how an element looks. `update()` controls how it responds to pygame events and changes over time.

If your custom element needs its own update logic, override `update()`:

```python
from typing import Iterable

@override
def update(self, events: Iterable[pg.Event], dt: float):
    super().update(events, dt)

    # Custom update logic
```

As with `draw()`, call the base implementation when you want to preserve the behavior provided by `GUIElement`. This is strongly recommended here, as you would loose helpful properties like `hovered` and the entire conditional styling for this element without it.

For example, a custom element might react to a mouse button:

```python
@override
def update(self, events, dt):
    super().update(events, dt)

    for event in events:
        if event.type == pg.MOUSEBUTTONDOWN:
            # Custom behavior
            ...
```

A more complete example could maintain state:

```python
class CustomElement(GUIElement[CustomElementStyle, CompleteCustomElementStyle]):
    def __init__(self, rect, style: CustomElementStyle | None = None):
        super().__init__(rect, style=style, base_style=CustomElement.default_style)

        self.clicked = False

    @override
    def update(self, events, dt):
        super().update(events, dt)
        
        self.clicked = False
        for event in events:
            if event.type == pg.MOUSEBUTTONDOWN:
                if self.rect.collidepoint(event.pos):
                    self.clicked = True
```

The important distinction is:

`draw()` handles how the element is rendered and `update()` handles how the element responds to events or changes state.

### Override _rerender() for optimization
The `_rerender()` method of an element is responsible for calculating all drawing-relevant data, like recalculating style from conditional styles or rerendering fonts. When creating a custom element, you generally shouldn't calculate cacheable data every time `draw()` is called. Unfortunately, this also makes updating drawing-relevant data more complicated. Let's take a slightly modified `StaticLabel` as an example:

```python
class StaticLabel:
    def __init__(self, rect, text, style):
        self.rect = rect
        self.text = text
        self.style = style
    
    def set_text(self, text):
        self.text = text
        self._rerender()
    ...
    def _rerender(self):
        super()._rerender()
        topLeft = Vector(self.rect[:2])
        widthHeight = Vector(self.rect[2:])
        self.text_surface = self.style.font.render(self.text, True, self.style.text_color)
        self.text_rect = self.text_surface.get_rect(center=(topLeft + 0.5*widthHeight).components)
```

As you can see, `_rerender()` is responsible for rerendering the text and recalculating its position so it's still centered in the `StaticLabel`.

One important thing to note is the not really python-like `set_text()` method. Since just setting the text property from outside the class with something like `label.text = "New Text"` would not automatically trigger a rerender of the text, you would not see any changes. Thus, a setter method is required so that we can also run the `_rerender()` method every time the text is changed.

You should also implement setters for drawing-relevant properties in your class, since calling `_rerender()` sparsely is one of the main optimization points of the method and calling it manually from outside the class is not recommended.

And as always, make sure to call `super()._rerender()` before doing your own calculations, since you would lose conditional style evaluation and the automatic background.

### Override other behavior when necessary

`draw()` and `update()` are the main extension points, but a custom element does not have to stop there.

The same principle applies to any overridable behavior provided by `GUIElement`.

A custom element should generally follow this pattern:

```python
@override
def some_method(self, ...):
    super().some_method(...)

    # Custom behavior
```

Call the base implementation when the original behavior is still required, and omit it only when you intentionally want to replace that behavior.

This allows custom elements to build on top of the existing GUI framework instead of duplicating its functionality.

### Apply custom styles at runtime

Because the element uses the framework's style system, its style can be updated after creation.

For example, the complete style can define an `apply()` method:

```python
@dataclass
class CompleteCustomElementStyle(Style):
    outline_color: pg.typing.ColorLike

    def apply(self, target: 'CustomElement | None' = None):
        if target:
            target.update_style(self)
        else:
            CustomElement.default_style = self
```

With a target:

```python
new_style = CompleteCustomElementStyle(
    outline_color=(0, 0, 255)
)

new_style.apply(custom_element)
```

the style is applied to that particular element.

Without a target:

```python
new_style.apply()
```

the style becomes the new default for `CustomElement`.

This provides two different levels of customization:

individual element with `element.update_style(...)`

entire element class with `CustomElement.default_style`

This also allows complete styles for that element to be added to a `Theme`, since `Theme` relies on the completed style's `apply()` method for default styles.

### Use the custom element

Once the class is implemented, it can be used anywhere a normal `GUIElement` can be used.

With the default style:

```python
custom_element = CustomElement([0, 0, 300, 50])
```

Or with an instance-specific style:

```python
custom_element = CustomElement([0, 0, 300, 50],
    style=CustomElementStyle(
        outline_color=(0, 255, 0)
    ),
)
```

Using the custom element in a container:

```python
container = Container([0, 0, 500, 500], VerticalLayout())

element = CustomElement([0, 0, 200, 50])
container.add(element)
```

The container and layout system does not need to know that this is a custom class. The element participates in the GUI system through its `GUIElement` interface.

## Putting the pattern together

A minimal custom element therefore follows this structure:

```python
from dataclasses import dataclass
from typing import override

import pygame as pg

from pygame_utils_likeablejuniper.core.element import GUIElement
from pygame_utils_likeablejuniper.style.style import Style


# Define the configurable style.
@dataclass
class CustomElementStyle(Style):
    outline_color: pg.typing.ColorLike | None = None


# Define the complete/default style.
@dataclass
class CompleteCustomElementStyle(Style):
    outline_color: pg.typing.ColorLike

    # IMPORTANT: forward reference using '<type>', since CompleteCustomElementStyle and CustomElement rely on each other
    def apply(self, target: 'CustomElement | None' = None):
        if target:
            target.update_style(self)
        else:
            CustomElement.default_style = self


# Extend GUIElement and associate the styles.
class CustomElement(GUIElement[CustomElementStyle, CompleteCustomElementStyle]):
    # Define the default style.
    default_style = CompleteCustomElementStyle(
        outline_color=(255, 0, 0)
    )

    # Connect the style to GUIElement.
    def __init__(
        self,
        rect,
        style: CustomElementStyle | None = None,
    ):
        super().__init__(
            rect,
            style=style,
            base_style=CustomElement.default_style,
        )

    # Customize rendering.
    @override
    def draw(self, screen):
        super().draw(screen)

        pg.draw.rect(
            screen,
            self.style.outline_color,
            self.rect,
            2,
        )

    # Customize behavior when necessary.
    @override
    def update(self, events, dt):
        super().update(events, dt)

        # Custom update logic goes here.
```

The key idea is that a custom element should extend the framework rather than reimplement it. GUIElement remains responsible for the common GUI-element infrastructure, while the subclass defines what makes the new element special: its styles, rendering, state, and behavior.
