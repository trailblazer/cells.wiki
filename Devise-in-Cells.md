To use your Devise Helpers, eg. current_user, user_signed_in?, etc, just do

```ruby¬
class TransactionWidget < Apotomo::Widget¬
  ··include Devise::Controllers::Helpers¬
  ··helper_method :current_user #all your needed helper¬

  ··def foo¬
  ····puts current_user¬
  ··end¬
  ```

this works for cells and apotomo