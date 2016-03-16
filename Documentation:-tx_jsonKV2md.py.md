#1. Running the script

To run the tx_jsonKV2md.py script, navigate into the `_locales/lib` directory and run `python tx_jsonKV2md.py`

#2. What the script does

When translated files are returned from Transifex, they are processed by the `tx_jsonKV2md.py` script according to the following steps. 

Transifex returns one JSON KV file for each translated language. These files are returned to `_locales/{LANG}/` and they are named `tx_jsonKV_{LANG}.json`. 

Like the JSON KV file that was sent to Transifex, these returned files are flat JSON KV files. Each `key` identifies the translated markdown filename and the corresponding YAML front-matter or markdown content that has been translated. 

In the case of nested YAML front-matter, the subkeys that contain the translated key are also included in the JSON KV key name. For more information about this, see step ==[2.4](LINK)== in the markdown to JSON KV conversion documentation. 

`tx_jsonKV2md` cycles through each language in `config.py`, performing the following actions for each. 

*Note: The language array in `config.py` is, at present, manually populated. In the future, it should be populated using some type of link to the panicbutton.io Transifex interface, which lists all available languages for translation. This is to be addressed in future iterations of the script.*

1. First, it creates a JSON dictionary from the file `_locales/{LANG}/tx_jsonKV_{LANG}.json`. 

2. Next, it splits this JSON dictionary into objects, each of which represents the translated content of one of the markdown file that were fed into the JSON KV file during the markdown -> JSON KV conversion process. 

Each JSON key is added as an attribute of the object. 

Nested JSON keys (ie those that are contained within subkeys) are stored as attributes nested inside of objects. There is an object that represents each level of subkey. So, if there is a key, "title" inside of a subkey, "action", inside of a subkey, "checklist," then a "checklist" object will be created and appended to the markdown file object. Another object, "action," will be appeneded to the "checklist" object, "title" will be added as a key to the "action" object. This allows the objects to grow in the tree-like structure that is representative of the YAML front-matter that will eventually result. 

*Note: the above is very difficult to describe, and I think it could be done with clearer language. To see the process, see function `breakfiles` and the helper functions that branch off of it.*

Once all attributes have been assigned and sub-objects created, each markdown file's object is placed into a dictionary (`jsonObj.obj_dict`), the keys of which are the markdown filename. 

4. For each markdown file object in the dictionary of objects `jsonObj.obj_dict`, if the object contains the top-level attribute "content", this attribute represents the markdown text of the file, not a piece of YAML front-matter. In this case, the "content" value is written to a text document, `_locales/{LANG}/temp/{FILENAME}.md_translated.txt`

5. Each markdown file's object is merged with contents of the "original", untranslated JSON, located in `_locales/lib/temp/{FILENAME}.json.orig`. Translated content replaces untranslated content; this is made possible because the keys of each set of translated / untranslated content are identical.

The resulting JSON dictionary, in which all translated content has replaced the original, English content, is written as JSON to `_locales/{LANG}/temp/{FILENAME}.md.trans.json`. Importantly, this file contains *only* YAML front matter; markdown content, mentioned in step #4 and not included in the `.json.orig` files is excluded. 

5. Each `.trans.json` file is piped through the command line tool `json2yaml`, converting the json into YAML. This YAML content is written to `_locales/{LANG}/temp/{FILENAME}.md.trans.yaml`. 

6. Finally, the markdown content is created. A markdown file is created at `_posts/{lang}/{FILENAME}.md`.

7. The YAML front matter at `_locales/temp/{FILENAME}.trans.yaml` is processed to (a) correctly order the contents, per the alphanumeric key (b) remove the alphanumeric key from the YAML front matter item name (c) adjust the spacing, which is inflated by the `json2yaml` command line tool in step #5. 

8. The processed YAML front matter is written into the markdown file created at `_posts/{lang}/{FILENAME}.md`, between the necessary YAML demarcations, "---". 

9. The markdown text -- `_locales/{LANG}/temp/{FILENAME}.md_translated.txt` -- is opened and appended to `_posts/{LANG}/{FILENAME}.md`, completing the conversion process. 