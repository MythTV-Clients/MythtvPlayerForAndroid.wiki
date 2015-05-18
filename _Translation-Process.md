### *MythTV Player For Android* Translations (I18N)

The project welcomes users willing to translate the
strings used in the application.

The following steps are recommended:

1. Check *GitHub* for [existing translations](https://github.com/MythTV-Clients/MythtvPlayerForAndroid/tree/master/app/src/main/res)
 - Look for directories under the above like: `values-de` (the German translations)
 - Under the directory, look for a file named `strings.xml`
1. Check for:
 - Open translation [*issues*](https://github.com/MythTV-Clients/MythTvPlayerForAndroid/issues?labels=translations&page=1&state=open)
 - Closed translation:
[*issues*](https://github.com/MythTV-Clients/MythTvPlayerForAndroid/issues?labels=translations&page=1&state=closed)
1. If there are no existing translations or history of plans to create them,
 - Create a new [*issue*](https://github.com/MythTV-Clients/MythTvPlayerForAndroid/issues/new)
 - For the `Title`, use "Add \<new language\> translation"
 - A developer will set the `translations` *Label*
 - This will track the submission and alert others that it's in progress
 - By using the *issues* list, contributors can talk to others, perhaps splitting the job of translating in half...

#### Submitting the new (or updated) translations

There are three ways to submit translations work:

1. In *GitHub*, create a `fork` (preferred)
 - Complete the translation in the private copy of [strings.xml](https://github.com/MythTV-Clients/MythTvPlayerForAndroid/blob/master/core/src/main/res/values/strings.xml)
 - Add a new directories (for core, mobile and tv) like values-de
 - Copy the values/strings.xml files and put them in the directories above
 - Issue a `Pull Request`
1. Use Android Studio's translation feature
 - Open the strings.xml file and note the ability to invoke the translations editor
1. Get a copy of [strings.xml](https://github.com/MythTV-Clients/MythTvPlayerForAndroid/blob/master/core/src/main/res/values/strings.xml), the default translations file
 - Using any editing tool (that supports the character set of interest,) complete the translation
 - Paste the new `strings.xml` file to the newly created issue
1. There is also an `arrarys.xml` file that needs to be translated (it's much smaller)
A developer will merge the new translation with the official source.

####And most important, thanks for helping the *MythTV Player For Android* project!!!