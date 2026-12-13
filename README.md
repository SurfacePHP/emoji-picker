# SurfacePHP EmojiPicker

Native searchable emoji picker. Install `surfacephp/emoji-picker` from a private Composer repository
and rebuild your native app. The package selects the NSH `emoji-picker`
feature through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\EmojiPicker\EmojiPicker;

EmojiPicker::view('emoji', onSelect: $onSelect);
```

The select handler receives the native selection payload. Set searchable to false to hide search.

Use the returned node in your SurfacePHP component tree.
