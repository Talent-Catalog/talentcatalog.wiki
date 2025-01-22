# Translation
The TC Candidate Portal is available in a number of different languages. To facilitate this, we use an S3 bucket for dictionary storage, maintained in-code and via the translations tabs in the Settings section of the Admin Portal UI. Production and staging share one bucket, while our dev environments utilise another.

Instead of using hard-coded text in the front-end, we interpolate a key accompanied by a translate pipe, which displays the value in each user's selected language. Translated values are provided manually via the translations tabs in the Settings section of the Admin Portal UI. If no values have been entered for a given key, the key is displayed to the user; if only the English has been provided, we display that. 

We also use keys in the Admin Portal, though at time of writing it is only available on English: in doing so, we preserve the future option to add other languages, and also to share code between applications.

## Adding General Translations
- In your Angular template, where you would otherwise place your hardcoded text, add a key value accompanied by the translate pipe, e.g.` {{ "CHAT_INFO.LABEL.PURPOSE" | translate }}`.
- Add this key with a null value to the `ALL_FIELDS` nested object in `general-translations.component.ts`.
- Your new key will now appear in Admin Portal > Settings > Translations (general) where you can enter and save the desired value for each language, which will display the proper translation in your dev environment.
- You will also need to add the new translation to TC staging and production. They share the same dictionary, so you only have to repeat the previous step in staging.
- Note however that your new key will not appear among the staging translations until your new code has been merged and staging redeployed. For that reason we add it to the relevant Release Planning ticket in Zenhub, which ensures it won’t be forgotten. 

## Removing General Translations
- If you need to remove a translation, first make certain that the key is not used elsewhere in the code.
- If it is not, then you can simply delete it from the `ALL_FIELDS` nested object in `general-translations.component.ts`.
- Your changes will be reflected immediately in development, and in staging and production once your code is merged and deployed.