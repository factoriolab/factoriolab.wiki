Thank you for your interest in translating FactorioLab! This is intended as a guide for anyone who would like to provide a translation for a language they use to be supported in FactorioLab.

## Step 1

If you are familiar with Git and GitHub, fork the repository and open [this file](https://github.com/factoriolab/factoriolab/blob/main/src/assets/i18n/en.json).

Otherwise, download [this file](https://raw.githubusercontent.com/factoriolab/factoriolab/main/src/assets/i18n/en.json).

## Step 2

You may wish to prettify the JSON to make it more readable while translating. I suggest pasting the JSON into a website like https://jsonformatter.org/json-pretty-print, or use your own code formatter.

Make a copy of the `en.json` file using the language code you are translating for. Name it using the locale key for the target language; you can use [this site](https://www.w3schools.com/tags/ref_language_codes.asp) as a reference.

## Step 3

The hard part - translate each value in the JSON file from English into the target language. Some keys contain HTML code, `\n` values, and `{{ key }}` substitution parameters; avoid changing any of these. 

## Step 4

If you are familiar with Git and GitHub, submit a pull request with your translation file. You are welcome to add the supporting code to the application for the new language as well, otherwise I can provide support to connect the translation file to the application.

Otherwise, feel free to submit the translation file as a [new issue](https://github.com/factoriolab/factoriolab/issues/new?assignees=&labels=enhancement&template=feature_request.md&title=), or in [Discord](https://discord.gg/N4FKV687x2).
