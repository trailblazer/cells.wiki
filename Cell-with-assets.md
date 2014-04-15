application.rb

config.assets.paths << "#{Rails.root}/app/cells/comment/assets"

application.css

@import 'comments'; // FIXME: this is from a cell. do we want to refer to that here?

application.js

//= require comments
//= require comments-touch