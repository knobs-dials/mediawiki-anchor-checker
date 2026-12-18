# mediawiki-anchor-checker

This serves a very specific purpose: checking whether links between pages within a mediawiki wiki will work as expected:
- checks whether internal mediawiki links with an #anchor match a header in the target page
- checks duplicate section names

# Limitations
First version, doesn't do everyting I want yet.

Does not persist anything, which implies it is only reasonable to run on small wikis. 
It checks my ~1000-page wiki in a minute, which is more than good enough for me.
...but you really DON'T want to run this against wikipedia.

Does not understand all the header-string-mangling that mediawiki does yet  (it's not documented, bleh),
so gets unusual cases wrong.


# Dependencies
- pywikibot, which is doing most of the heavy lifting, 
- networkx, which makes it easier to select links we _can_ check while we're still fetching (this dependency could be removed because I use only a tiny part of it that could be imitated anyway)

Which is covered by `pip3 install pywikibot networkx`

# Setup

Create a `user-config.py` in the same directory. Mine looks something like

        mylang = 'en'
        family = 'placeholder'
        usernames['placeholder']['en'] = 'TestingAnchorBot'
        family_files['placeholder'] = 'https://wiki.example.org/api.php'
        
For ''some'' more explanation, see e.g. https://www.mediawiki.org/wiki/Manual:Pywikibot/user-config.py and https://www.mediawiki.org/wiki/Manual:Pywikibot/Use_on_third-party_wikis


# TODO: 
- put more work in getting the link/anchor normalization right - based on what mediawiki actually does for you because right now it mentions some links that do actually work as broken
- consider anchors in the wiki text to be targets too
- stop complaining about non-encoded anchors - mediawiki serving works around those anyway
- same for redirects, because both name and anchor can vary
- include checks of redirects, in a sensibly-reported way.
  - including checks of broken redirecta
- add command line parameters


# CONSIDER:
- discover page names as we go (right now we hope that prefix search for [a-z0-9] gets most things)
- remove the threading, it's probably not worth the complexity. This is one example where back-and-forth sort of concurrency is good enough



