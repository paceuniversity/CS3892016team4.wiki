![](http://i.imgur.com/ZqsGUo1.png?1)

* MainActivity: Tabbed activity with 3 tabs: Information, News and Checklist. Every tab has its fragment related that is managed by a FragmentPagerAdapter.

* Information tab: A fragment with a list of CardViews, one for each section of information. When a CardView is clicked, it opens a new activity related to it.

* News tab: A fragment with a list of CardViews, one for each article. The article is retrieved by Webhose.io API. In this API, the language of the articles, words that should be in the text is chosen and the responses are retrieved by JSON and integrated in the view by an AsyncTask

* Checklist tab: A dynamic list of checkboxes about actions to prevent Zika virus spread. The app give some actions as suggestion and allows the user to add customized ones. When the checklist is saved, a daily notification is set to remind the user about it and can be changed in the Settings page.