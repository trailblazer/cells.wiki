# General errors

## I get 'undefined method `url_options' for nil:NilClass'

### Or "undefined method `protect_against_forgery?' for nil:NilClass"

Your tests have a controller dependency, which can be fixed by using ::controller to specify the controller in your test case.

    class SongCellTest < Cell::TestCase
      controller SongsController