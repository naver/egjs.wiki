egjs 2.0.0 rewrote egjs 1.x to separate the components of egjs 1.x into independent projects

- to keep lighter and concentrating the feature as is
- to have competitive functionality
- speeding up development process to being evolved fulfilling necessities

major changes in egjs 2.0 are as follows.

- Removed jQuery dependency transitioning to vanillaJS
- Transition to ES6/7
- eg.MovableCoord is completely rewritten under the name eg.Axes.
- Some of the utility functions in eg namespace are separated by eg.Agent, eg.rotate.
- Deprecated and Removed eg.Class, eg namespace utilities

### Download
egjs 2.0 provides each repository.
`todo`

### Change Break
#### 1. eg.MovableCoord is completely rewritten under the name eg.Axes.
If you used eg.Movablecoord, change it to eg.Axes.

For more information, see the following: 
https://naver.github.io/egjs-axes/

#### 2. `option` method of eg.Component is removed.

#### 3. egjs 2.0 no longer provides jquery plugins. (expect jQuery.animate/pause/resume)
- jQuery.persist(key, state)
- jQuery.fn.flicking()
- jQuery.fn.infiniteGrid()
- jQuery.fn.visible()
- jQuery custom events
  - rotate
  - scrollEnd
  - flicking:beforeFlickStart
  - flicking:beforeRestore
  - flicking:flick
  - flicking:flickEnd
  - flicking:restore
  - infiniteGrid:append
  - infiniteGrid:layoutComplete
  - infiniteGrid:prepend
  - visible:change

#### 4. Removed `rotate` event of jQuery.
