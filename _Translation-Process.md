### *MythTV Player For Android* Translations (I18N)

The project welcomes users willing to translate the
strings used in the application.

The following steps are recommended:

1. Check this *GitHub* directory for [translations](https://github.com/MythTV-Clients/MythtvPlayerForAndroid/blob/master/presentation/src/main/res), [for example](https://github.com/MythTV-Clients/MythtvPlayerForAndroid/blob/master/presentation/src/main/res/values/strings.xml)
 - Look for directories under the above like: `values-de` (the German translations)
 - Under the directory, look for a file named `strings.xml`
 - There are also a handful of words in `values/arrays.xml` in the directory above too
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

There are three ways to submit translations work. Either of the 1st two are preferred:

1. In *GitHub*, create a `fork`
 - Complete the translation in the private copy of the presentation [strings.xml](https://github.com/MythTV-Clients/MythtvPlayerForAndroid/blob/master/presentation/src/main/res/values/strings.xml)
 - Create a branch
 - Add a new directories (for presentation) like values-de
 - Copy the values/strings.xml files and put them in the directory above
 - Commit
 - Issue a `Pull Request`
1. Use Android Studio's translation feature
 - Create a new branch, e.g. feature/issue_nnn_\<language\>
 - Open the strings.xml file (~/StudioProjects/MythtvPlayerForAndroid/presentation/src/main/res/values/strings.xml) and select `Open editor` near the upper right
 - Commit and issue a PR as above
1. Get a copy of the two strings.xml files in the *GitHub* section above
 - Using any editing tool (that supports the character set of interest,) complete the translation
 - Paste the new `strings.xml` file to the newly created issue

Don't forget the `arrarys.xml` file mentioned earlier.

A developer will merge the new translation with the official source.

####And most important, thanks for helping the *MythTV Player For Android* project!!!
