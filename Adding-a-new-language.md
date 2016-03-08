#Adding a new language to Panicbutton.io


When adding a new language to the site panicbutton.io, there are several necessary steps to integrate that language into the existing [translation workflow](https://github.com/iilab/openmentoring-content/wiki/Translation-Workflow). 


* The language must be added in the python [config file](https://github.com/naturalshine/panicbutton.io/blob/contentascode/_locales/lib/config.py), which feeds the python Transifex translation scripts. The language is added as a two-letter [ISO code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) to the existing array in the config.py file.

* There are several site-specific translation issues on panicbutton.io. [This file](https://github.com/PanicInitiative/panicbutton.io/blob/master/_posts/mobile/0001-01-01-setup-language.md) and [this file](https://github.com/PanicInitiative/panicbutton.io/blob/contentascode/_posts/mobile/0001-01-01-settings-language.md) are used in the PanicButton Android application, and each contains translated content that is not currently integrated into Transifex. Thus, when adding a new language to panicbutton.io, the content must be manually updated here until this idiosyncratic content is adjusted. 