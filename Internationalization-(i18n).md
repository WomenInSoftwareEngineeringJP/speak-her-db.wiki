# Overview

Currently the SpeakHer website supports two locales:

- English
- Japanese

We are open to supporting other languages if there is translation support


# Implementation

Translations are configured using Vue-i18n.

You can find the relevant code under /web/src/i18n:

```
/i18n:
 +- /locales
     +- en.json
     +- ja.json
 +- i18n.js 
```

`i18n.js` contains the configuration for Vue-i18n. It's imported by `main.js` and passed into the Vue instance. Under `locales`, we see the translation files. These are in [JSON](https://www.json.org/json-en.html) format.
