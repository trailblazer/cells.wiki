## Layout

Current way

```ruby
Cell.new(..., layout: Layout::Cell)
```

We need to be able to configure the layout at call-time, too (or only there). Otherwise, it's very clumsy to add a controller-wide layout.

```ruby
cell = Cell.new(layout: ..) # happens in cell(...)
cell.(we need layout here) # happens in {render cell()}
```