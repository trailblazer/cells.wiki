# Questions

## Layout class method

Is anyone using `Cell::layout` to set a cell-wide layout?

```ruby
class Cell::Form < Trailblazer::Cell
  layout :bla
```

## Cell instance

Do we really need the cell *instance*? I envision the public API to be `cell(...)` and that's it.
Is anyone using cell instances and passing down the cells in nested setups, eg

```ruby
Email: <%= user_cell.email %>
```

# Design

## Layout

Current way

```ruby
Cell.new(..., layout: Layout::Cell)
```

People have to override `Controller#cell`.

```ruby

  def cell(cell_class, model, options={})
    super(cell_class, model, options.merge(layout: Layout::Cell::Authentication)) # FIXME: this interface sucks.
  end # FIXME
```


We need to be able to configure the layout at call-time, too (or only there). Otherwise, it's very clumsy to add a controller-wide layout.

```ruby
cell = Cell.new(layout: ..) # happens in cell(...)
cell.(we need layout here) # happens in {render cell()}
```

## Ad-hoc views

Currently, when you want to evaluate a ERB view passed as a string, this is how it's done (and it sucks).

```ruby
class Final < Cell::ViewModel
      def show(html:, **locals)
        render view: html, locals: {**locals}
      end

      def find_template(view:, **, &block)
        template = Tilt::ERBTemplate.new { view }
      end
    end
```

### Hook to customize final rendering

When you want to parse a rendered *markdown* view into HTML.

```ruby
def render_layout(name, options, content)
        content = Kramdown::Document.new(content).to_html

        super(name, options, content)
      end
```

### Return values

After rendering a cell, it would be cool to have some result/return object or at least an array with public content? (not sure how to do it)

```ruby
html = cell.(:show, snippet: snippet_name, path: @path)
          headers = cell.instance_variable_get(:@headers)
```