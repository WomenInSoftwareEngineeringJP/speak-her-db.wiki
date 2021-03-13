# Overview

Our initial architecture is "serverless", meaning we rely on cloud tools such as Netlify and AirTable rather than running our own web server.

![Architecture Diagram of the project](https://github.com/WWCodeTokyo/speak-her-db/blob/1b330be25b1064b3332c526be043b1f5f764d4b4/Architecture%20Diagram.png)

# Frontend

## Vue.js

This site is built using the [Vue.js framework](https://vuejs.org/). Under the hood, Vue uses [Webpack](https://webpack.js.org/), Babel, and JavaScript.

### Vuelidate
This is a library we use to perform validations, e.g. making sure that the user enters sensible inputs. Read the docs here: https://vuelidate.js.org/

### Vue-i18n

Our site targets an international audience, with initial versions in English and Japanese. The software nickname i18n is a shorthand for "internationalization". We use the [Vue-i18n library](https://kazupon.github.io/vue-i18n/) to handle various translations of our site.

### Vuetify

The [Vuetify library](https://vuetifyjs.com/en/) provides [Material Design](https://material.io/design) components as layout elements for our pages.


# Backend

## Netlify

Netlify hosts our website, and performs some functionality.

### Netlify Forms
We use forms to collect data for speaker nominations as well as message requests.



## AirTable

An easy-to-use, spreadsheet like database.

## Heroku

Currently in progress, we are planning to migrate from AirTable to Heroku once we exceed the free tier of Airtable. 





