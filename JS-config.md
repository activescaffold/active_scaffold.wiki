You can configure some JS options. For it, set them in @ActiveScaffold.js_config@ hash, in an initializer or application controller:

```ruby
    ActiveScaffold.js_config = {...}
```

h2. Scroll on close

When a form is closed, the row can be out of viewport, so you can enable scrolling to the row, either always or when is out of viewport.

```ruby
    # Scroll element to top when is out of viewport
    ActiveScaffold.js_config = {:scroll_on_close => :checkInViewport}
    # Scroll element to top always
    ActiveScaffold.js_config = {:scroll_on_close => true}
```

By default checkInViewport is set.