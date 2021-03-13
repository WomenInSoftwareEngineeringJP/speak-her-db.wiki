# Overview

Our initial architecture is "serverless", meaning we rely on cloud tools such as Netlify and AirTable rather than running our own web server.

![Architecture Diagram of the project](https://github.com/WWCodeTokyo/speak-her-db/blob/1b330be25b1064b3332c526be043b1f5f764d4b4/Architecture%20Diagram.png)

# Frontend

## Vue.js

This site is built using the [Vue.js framework](https://vuejs.org/). Under the hood, Vue uses [Webpack](https://webpack.js.org/), [Babel](https://babeljs.io/), and [JavaScript](https://www.javascript.com/).

### Vuelidate
[Vuelidate](https://vuelidate.js.org/) is a library we use to perform validations, e.g. making sure that the user enters sensible inputs. 


Here's a [short article about how we wrote a custom validator for Japanese](https://medium.com/@annkilzer/validating-japanese-input-with-vuelidate-and-vue-js-ccdb91d70d36).

### Vue-i18n

Our site targets an international audience, with initial versions in English and Japanese. The term ["i18n"](https://en.wikipedia.org/wiki/Internationalization_and_localization) is a shorthand for "internationalization". We use the [Vue-i18n library](https://kazupon.github.io/vue-i18n/) to handle various translations of our site.

The locale files are stored as JSON with names such as `en.json` and `ja.json`

Read more about how localization works on the [i18n page](https://github.com/WWCodeTokyo/speak-her-db/wiki/Internationalization-(i18n)).

### Vuetify

The [Vuetify library](https://vuetifyjs.com/en/) provides [Material Design](https://material.io/design) components as layout elements for our pages.


# Backend

For privacy and security reasons, the production configurations are only accessible to project owners. However, we thought it would be helpful to share what's happening for the sake of learning.

## Netlify

[Netlify](https://www.netlify.com/) hosts our website [https://speakher.jp](https://speakher.jp), and performs some basic functionality.

### Netlify Forms
We use forms to collect data for speaker nominations as well as message requests.

### Netlify Functions

TODO

## AirTable

An easy-to-use, spreadsheet like database.

TODO: link sample DB

## Heroku

Currently in progress, we are planning to migrate to [Heroku](https://dashboard.heroku.com/) once we exceed the free tier of Airtable. The implementation will use Ruby and [PostgreSQL DB](https://www.postgresql.org/)





