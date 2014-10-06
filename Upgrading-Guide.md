# 3.x to 4.0

The old dialect `Cell::Base` and `Cell::Rails` got superceded by `Cell::ViewModel`. So, every cell should start like

```ruby
class SongCell < Cell::ViewModel
  def show
    render
  end
```

This also changes a few semantical things in your cell.

### render_cell helper

The helper `#render_cell` got replaced with `#cell`.

```ruby
cell(:song, Song.find(1), genre: "Heavy Metal")
```

The first argument is a model to present, then a hash with additional parameters can be passed. It will return the cell instance. In a view, this will automatically call `#to_s`, which internally invokes the `#show` method.

### Multiple public methods

Often, people use one cell class with multiple public methods to render different views. If you don't want to render the `#show` method use `#call`.

```ruby
cell(:song, Song.find(1)).call(:details)
```

Of course, this assumes you have a method `#details`.

```ruby
class SongCell < Cell::ViewModel
  def details
    render
  end
```

### Options

Passing options used to work like this.

```ruby
render_cell(:comment, @comment, layout: :fancy)
```

This still works with `#cell`. However, those options are now available via `#options`.

```ruby
def show
  render layout: options[:layout]
end
```

You can still pass options to the method directly, this works as follows.

```ruby
render_cell(:comment, @comment).call(:show, layout: :fancy)
```

Your action method will then need to process those options.

```ruby
def show(layout=default)
  render layout: layout
end
```
* template_engine
* view_paths
* passing options to call
* how to access options from cell

* Caching, blocks
