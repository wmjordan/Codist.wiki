## ClassificationTypes.json

`ClassificationTypes.json` is an optional configuration file, which allows you to add extra classification types to Visual Studio.

A classification type is used in Visual Studio to denote a syntax highlight element.

Various syntax highlight styles have their own classification types. When syntax highlight is working, a tagger will parse the document and assign various classification types to text spans. Visual Studio check those classification types and associate those spans with syntax highlight styles.

It is of little use for your to define your own classification types without a tagger which tags document spans with classification types. However, from Codist 8.0 on, it is possible to define custom tagger with various Regular Expressions and corresponding classification types. Thus, you can define your own classification types and custom taggers to have your code documents highlighted as you like.

To define your own classification types, place a file named `ClassificationTypes.json` into the configuration folder of Codist. The configuration folder could be opened via the "Open Config Folder" button in the Options page.

The following is a sample of `ClassificationTypes.json`.

````json
{
	"items": [
		{ "name": "Yellow", "background": "#FFCC00", "foreground": "#0000CC" },
		{ "name": "Large", "fontSize": 25 },
		{ "name": "Bold", "bold": true },
		{ "name": "Italic", "italic": true },
		{ "name": "Underline", "underline": true },
		{ "name": "Bold Italic", "bold": true, "italic": true },
		{ "name": "Bold Underline", "underline": true, "bold": true },
		{ "name": "Italic Underline", "underline": true, "italic": true }
	]
}
````
After that file is placed into the folder, restart Visual Studio and you will see them listed in the Customize Codist Syntax Highlight window.

![image](https://github.com/user-attachments/assets/fad0cd40-ac20-4bda-8e22-9de5961a57ce)


## Codist.ct.json

`Codist.ct.json` an optional configuration file, which allows you to use Regular Expression or simple string to highlight your code.
To make it work, first you must enable Codist's Advanced Syntax Highlight feature, then place a `Codist.ct.json` file into the folder of your code files.

The following is a sample of `Codist.ct.json`.

````json
[
	{
		"file": "\\.md$",
		"items": [
			{ "match": "\\[(.+?)\\]", "tag": "Bold" },
			{ "match": "#([^#]+?)#", "groupTags": [ "Underline" ] }
		]
	}
]
````

The `file` field defines a Regular Expression which matches code file names. For instance, the above sample matches file names that end with `.md`.

`items` defines a series of items of tagger rules for those files having their file names matches the `file` pattern.

`match` defines a Regular Expression which is used to match code text.

When the `match` expression is matched, the corresponding segment of text will be assigned with a classification type named after the `tag` field. For instance, a piece of code having "`xxx[abc]xxx`" will match the first rule in the sample configuration file and "[abc]" will be highlighted with the syntax style of "Bold", the classification type defined in the aforementioned `ClassificationTypes.json`.

`groupTags` are used for Regular Expressions that have capture groups. For instance, a piece of code having "`xxx#abc#xxx`" will match the second rule and the first group "abc" (without the `#` around them) will be highlighted with the syntax style of "Underline".

The `file` expression is case-insensitive. If there is no `file` field in a rule set, the `items` will be applied to all files.

By default, the `match` expression is case-sensitive. To make it case-insensitive, add a `"ignoreCase": true` field to the corresponding item.

If the `Codist.ct.json` file is already in place, saving the file will apply the changes to opened documents. You need to make some modifications to the document or scroll the code window to refresh the changes.

If the `Codist.ct.json` file was not in place when you open a code file, the custom syntax highlight will not be initialized for that code file, you need to reopen the code file after saving the `Codist.ct.json` file.

---

**NOTE**:
Be careful about character escaping in JSON file. You need to **double the `\` (that is `\\`), to get a single `\`** in the Regular Expression. If you forget this, the configuration file will not be loaded.

The highlighter checks the patterns line by line. Thus multi-line expression is not supported. All Regular Expressions are evaluated to each single line in the code. The end of line characters are stripped. Use `$` to denote the end of a line.

---