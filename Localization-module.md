# 💁‍♂️ Intro
Even if your application supports only 1 language, it's a good practice to lay the architecture for localization in the very beginning. Then in the future, if another language should be supported you'll just have to add one more JSON file with translations.

# 🏴󠁧󠁢󠁥󠁮󠁧󠁿 Translations
Try to follow the next rules, but remember, that some of them might be changed or improved for the specific project, based on the internal discussions:
1) The files with translations should be kept in `JSON` format;
2) They should be named using language tags e.g. `en.json` etc.;
3) Try to use `camelCase` for the keys of translation strings e.g. `"userName": "User name"`. In the future, it'll be easier to use dynamic translations.

# 🐎 Usage
Actually, there are 2 ways, how to use translated strings. If you would like to use a translated string internally in the component then you'll need to use `useTranslation` hook. It'll look like this:
```js
const {t} = useTranslation();
t('useName'}
```
