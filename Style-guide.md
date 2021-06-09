## Quickstart

We use American English.

* [Voice and tone](#voice-and-tone)
* [Formatting](#formatting)
* [Using note, tip, alert, and so on](#using-note-tip-alert-and-so-on)
* [Writing best practices](#writing-best-practices)
* [Inclusive language](#inclusive-language)
* [Common terms](#common-terms)

### Voice and tone

### Formatting

* Use sentence case for titles, headlines, and headings.
* Use bold to refer to UI elements. For example: "Select **Apply** to save your changes".
* Use code formatting for filenames and paths. For example, "In your `src` directory . . . ".
* Use code formatting for keyboard actions. For example, "Press `ctrl + c` to copy".
* Match UI text exactly (spelling, case, and so on)
* Match brand names exactly. Thus "webpack" is always lowercase, while "Docker Compose" is always capitalized. In particular, note "JavaScript".

### Using note, tip, alert, and so on

Try not to overuse these, as they lose their impact.

The Material theme offers a [good selection](https://squidfunk.github.io/mkdocs-material/reference/admonitions/) of nicely formatted notes, tips, and so on.

* "Note" is the correct choice for most things.
* "Help" can be used for troubleshooting advice. For example: https://docs.codesee.io/en/latest/local/upgrade-local-version/
* "Warning" should only be used if there's a real chance of a user messing something up badly with a mistake / if lots of users are falling foul of a gotcha with the product.
* Try to reserve "Danger" for things that are irreversible and destructive. We want people to really pay attention to this one, so it should not appear often.

### Writing best practices

* Avoid passive voice. This reduces complexity and makes the docs more accessible.
* Try to use the present tense wherever possible. This reduces complexity and makes the docs more accessible.
* Avoid Latinate expressions such as e.g., etc. These can be a barrier for people with English as a second language. Some good alternatives are:
  * e.g. - for example
  * i.e. - in other words
  * etc. - and so on
* At the moment we tend to talk about the user as "you", for example: "You can change your settings by clicking . . .". Be consistent in this.
* Don't say simply. Or easily. Quite a lot of the time, readers will be in your docs because they're not finding it easy, or simple. Try not to annoy them further.

### Inclusive language

* Make sure your language is gender neutral
* Don't use words or symbols that are used as slurs or have extremist connotations (for example, the ok emoji is a common pitfall - it's an innocent sign that has been co-opted by the far right)
* Watch out for potentially ableist terms (for example, replace "insanely powerful" with "exceptionally/incredibly powerful")
* Avoid terms like blacklist/whitelist and master/slave (blocklist/allowlist and controller/agent are possible alternatives)


### Common terms

* CodeSee
* Data Flow
* Stories (capitalized, for example "View your Stories")
* CodeSee Local
* CodeSee Hosted
* Frontend (not front end or front-end)
* Backend
* Runtime
* Execution order
* Recording (in CodeSee, a recording allows you to inspect the source code, logic, and data values of your app in runtime execution order)
* Data flow
* Runtime data
* Call stack
* Side effects
* Expanders
* Expressions
* Code highlights
* Filters

## Advanced

For more style guideance, refer to the [Microsoft Style Guide](https://docs.microsoft.com/en-us/style-guide/welcome/).