# Documentation
To improve code readability and maintainability we aspire to document the code with clear explanations of components, classes, functions and variables. The documentation standard we have decided to follow is JSDoc for Angular and Javadoc for Java code. 

## Angular / JSDoc
For JSDoc we follow the [JSDoc style](https://jsdoc.app/about-getting-started) using annotations like @description for useful descriptions of components and @example to provide code examples.

## Java / Javadoc
For Javadoc we follow the [Javadoc style](https://www.baeldung.com/javadoc) using @code for code examples, @link for useful links and html for easy to read formatting.
# Guides
* [[Guide: Creating a new Candidate Form Task]]

# Translation
The TC Candidate Portal is available in a number of different languages. 

Translations are split into two types - which you can see represented on the Admin Portals Settings if you are logged in as a System Admin. UNder Settings you will see "Translations (general)" and "Translations (dropdowns)".


## Adding General Translations

General translations are stored in an AWS S3 bucket for dictionary storage, maintained in-code and via the "Translations (general)" tab in the Settings section of the Admin Portal UI. Production and staging share one bucket, while our dev environments utilise another.

Instead of using hard-coded text in the front-end, we interpolate a key accompanied by a translate pipe, which displays the value in each user's selected language. Translated values are provided manually via the translations tabs in the Settings section of the Admin Portal UI. If no values have been entered for a given key, the key is displayed to the user; if only the English has been provided, we display that. 

We also use keys in the Admin Portal, though at time of writing it is only available on English: in doing so, we preserve the future option to add other languages, and also to share code between applications.


- In your Angular template, where you would otherwise place your hardcoded text, add a key value accompanied by the translate pipe, e.g.` {{ "CHAT_INFO.LABEL.PURPOSE" | translate }}`.
- Add this key with a null value to the `ALL_FIELDS` nested object in `general-translations.component.ts`.
- Your new key will now appear in Admin Portal > Settings > Translations (general) where you can enter and save the desired value for each language, which will display the proper translation in your dev environment.
- You will also need to add the new translation to TC staging and production. They share the same dictionary, so you only have to repeat the previous step in staging.
- Note however that your new key will not appear among the staging translations until your new code has been merged and staging redeployed. For that reason we add it to the relevant Release Planning ticket in Zenhub, which ensures it won’t be forgotten. 

## Removing General Translations
- If you need to remove a translation, first make certain that the key is not used elsewhere in the code.
- If it is not, then you can simply delete it from the `ALL_FIELDS` nested object in `general-translations.component.ts`.
- Your changes will be reflected immediately in development, and in staging and production once your code is merged and deployed.

## Adding "Drop Down" Translations

Drop down translations are stored in our Postgres database. They can be managed from the "Translations (dropdowns)" tab in the Settings section of the Admin Portal UI.

The data is stored in a Postgres table called "translation". It holds translations in various languages for standard drop down values describe in other Postgres tables: country, language, language_level, occupation, education_level and education_major.

For example, let's look for the Arabic translation for the education level "Primary School" which has id 271 in the education_level table.
This SQL would find the arabic translation using the Postgres query:
`select value from translation where object_type = 'education_level' and object_id = 271 and language = 'ar'
`