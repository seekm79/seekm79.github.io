# tools

## build_product.py

Builds a product's help centre (`products/<slug>/help.html`) from the app's
own help articles and screenshots, so the website always matches the app.

1. In the app, capture the screens (needs the Flutter SDK, no device):

   ```
   cd ../dial-book/dialbook
   SHOTS=build/help_shots/phone SIZE=440x956  flutter test --dart-define=DIALBOOK_ANDROID_LOOK=true test_e2e/help_shots_test.dart
   SHOTS=build/help_shots/ipad  SIZE=1210x834 flutter test --dart-define=DIALBOOK_ANDROID_LOOK=true test_e2e/help_shots_test.dart
   ```

   (440×956 is an iPhone 17 Pro Max, 1210×834 an iPad Pro 11-inch on its
   side.) Each screen is saved as a PNG plus a JSON of every label on it
   with its position.

2. Build the page (needs Pillow: `pip3 install Pillow`):

   ```
   python3 tools/build_product.py products/dialbook \
     --app ../dial-book/dialbook \
     --phone ../dial-book/dialbook/build/help_shots/phone \
     --ipad  ../dial-book/dialbook/build/help_shots/ipad
   ```

   Screenshots are converted to WebP under `products/dialbook/img/`. Every
   `{label:key}` in an article becomes the real on-screen text, and labels
   that appear on the article's screenshot get a numbered marker.

Without `--phone`/`--ipad` the page is rebuilt from the images already in
`img/`.

The build writes `help.html` (English) and `help-<lang>.html` for every
language in `tools/help_ui.json` (16, including right-to-left Arabic). Each
page uses that language's help articles (`assets/help/<lang>/`), screen labels
(`lib/l10n/app_<lang>.arb`) and area names, falling back to English for
anything missing. The screenshots are English, so markers are found through
the English label and the legend shows the translated one. The header has a
language selector that links between the pages. To add a language, add its
entry to `help_ui.json` and make sure the app has its articles and `.arb`.

## Tomelumo

The app has no help articles inside, so they are in `tools/articles/tomelumo/<lang>/`,
in the app's 16 languages. `product.json` lists them (`help_areas`), with `languages`,
`intro`, the area names (`area_names`) and page texts (`ui`) of each language. After a
change in the English article, change the same article in the other languages too.

```
cd ../tomelumo
flutter test --dart-define=STORE_LOOK=true --dart-define=SITE_SHOTS=build/site_shots test_e2e/site_shots_test.dart
cd ../seekm79.github.io
python3 tools/build_product.py products/tomelumo --app ../tomelumo \
  --phone ../tomelumo/build/site_shots/phone --ipad ../tomelumo/build/site_shots/ipad
```

`privacy.html`, `terms.html` and `delete-account.html` are written by the app, so
that they say the same as its pages. Do not edit them here:

```
cd ../tomelumo
flutter test test/legal_pages_test.dart --dart-define=WRITE=true
```

## Adding a product

Copy `products/dialbook/` to `products/<slug>/`, edit `product.json`
(name, support email, store links, which screen each article shows), write
`index.html` and `privacy.html` for the product, and run the build. All
pages share `assets/site.css`.
