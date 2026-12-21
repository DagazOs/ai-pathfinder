# Conventions Template

Used during setup. It tells the AI what to look at when agreeing on
conventions with the owner. Each rule has four fields:
- **Purpose:** what the rule covers and why it matters.
- **Example:** how it could look.
- **Recommendation:** the suggestion that ships with AI Pathfinder.
- **If it does not fit:** how to adapt the rule to a language or
  framework that works differently.

The recommendations are proven defaults for owners without their own
preferences, and they give the AI a reason why such a rule is good.
Once agreed, conventions are followed strictly. Otherwise they lose
their purpose. Strict does not mean bloated: leave out what is empty or
trivial, as the rules below describe.

The agreed result goes into the CONVENTIONS section of `values.md`.
Translate the agreed rules to {{APP_STACK}} and note only the compact
result there. Do not copy this template.

## 1. File layout and naming

### Folder structure
Purpose:         where code lives, so owner and AI find things without
                 searching, and the structure can grow with the project.
Example:         folders can be sorted by different criteria, alone or
                 combined (PHP as an example):
                 - by kind:  abstract/, attribute/, class/
                 - by area:  core/, api/
                 - by use:   data/, model/, schema/
Recommendation:  do not prescribe a structure. Encourage an inexperienced
                 owner early to sort classes or scripts into subfolders,
                 before a single folder fills up.
If it does not fit: many frameworks enforce their own structure. Follow
                 it and sort only where the framework leaves room.

### Names of files and folders
Purpose:         names that are easy to read and never break because of
                 upper and lower case or spaces.
Example:         user_settings.php, shopping_cart.ts, main-menu.css
Recommendation:  strictly snake_case, or kebab-case. snake_case is the
                 clearest to the eye and free of errors from case
                 sensitivity and unexpected whitespace handling.
If it does not fit: some languages or tools require another style for
                 certain files (e.g. class files named after the class).
                 Follow that requirement for those files only and keep
                 snake_case for everything else.

## 2. Structure of classes and modules

### Order of parts
Purpose:         every file follows the same order, so owner and AI find
                 everything in the same place.
Example:
```
    namespace
    imports
    class
      constants          public → private
      properties         public → private
      constructor
      public methods
      protected methods
      private methods    helpers
      util methods       small pieces, called only by private methods
      magic methods
```
Recommendation:  the order above. It reads from the outside in: what
                 other code may use comes first, details follow further
                 down. A reader can stop as soon as the needed part is
                 found, and every helper sits below the methods that
                 use it.
                 Keep everything as private as possible. Make public
                 only what other code actually uses.
                 Leave out a level a class does not need. In a small
                 class, helpers and util methods often need no split.
If it does not fit: modules without classes (e.g. JS/TS with export
                 lists) follow the same idea: imports, constants,
                 exported functions, then internal helpers. Languages
                 without visibility sort by "used from outside" before
                 "internal". Special methods of a language (e.g. PHP
                 magic methods, Python dunder methods) go last, except
                 constructors such as Python's `__init__`, which keep
                 their place.

### Region markers
Purpose:         named, foldable regions group the parts of a file. The
                 editor can collapse everything that is not needed right
                 now, and the file reads like a table of contents.
Example:
```
    region  Namespace   (includes the imports)
    class               (no region needed)
      region  Consts
      region  Props
      region  Public
      region  Protected
      region  Helper
      region  Util
      region  Magic
```
Recommendation:  the regions above, following the order of parts. The
                 namespace region also holds the imports. The class
                 itself needs no region. "Public" can be split into
                 variations when a class benefits from it, for example
                 Get / Set, Read / Write or Dynamic / Static. Choose the
                 split that makes the class easiest to scan.
                 Leave out empty regions. Small files or classes need no
                 regions at all.
If it does not fit: use the region syntax the editor understands, so
                 regions can be folded (e.g. `//region` in PHP,
                 `//#region` in JS/TS, `#region` in C#). Where a language
                 has no region support, use a plain heading comment in
                 the same places that keeps the word "region", e.g.
                 `# region: Public`, so it is never mistaken for a
                 section comment.

## 3. Functions and methods

### Names
Purpose:         the name says what a function does, so a call can be
                 understood without looking inside.
Example:         loadUser(), calculateTotal(), isValid(), hasAccess()
Recommendation:  a name that says what the function does. Write names of
                 functions, methods and classes in the style that is
                 usual for the language.
If it does not fit: if the project or a framework already uses another
                 style, follow it consistently.

### Inner structure
Purpose:         every function is built the same way, so it reads top
                 to bottom without surprises, and the actual work only
                 starts once it is really needed.
Example:
```
    function name(args)
        // 1. Declare what the early returns need, return early where possible.
        // 2. Process.
        // 3. Build the response or return value.
```
Recommendation:  the three blocks above, in this order:
                 1. initial declarations and early returns, for example
                    on bad arguments or when there is nothing to do.
                    Declare here only what the early returns need.
                    Everything else is created during processing.
                 2. processing,
                 3. building the response or return value.
If it does not fit: very short functions may merge the blocks. Keep the
                 order anyway: checks first, work in the middle, result
                 last.

### Error handling
Purpose:         how errors are reported: thrown, returned as a result,
                 logged, or shown to the user.
Example:         throw an exception, return `false` or `null`, return a
                 result object with a status.
Recommendation:  none. There is no well-founded default. Ask whether the
                 owner already has a preference. Otherwise weigh the
                 options for this project and propose one.
If it does not fit: follow what the language or framework expects.

### Helper methods
Purpose:         when a private helper method is worth creating.
Example:         see Code Mode, Submode Refactor.
Recommendation:  the default from the Code Mode guide: create a private
                 helper only if more than one public method uses it, or
                 if a large subroutine must be moved out for readability.
If it does not fit: in modules without classes, the same applies to
                 internal, not exported functions.

## 4. Doc blocks

### When to write a doc block
Purpose:         every unit carries a clear description of what it does
                 and what it takes and gives.
Example:
```
    /**
     * Loads all orders of one customer.
     * @param int $customerId ID of the customer.
     * @return list<Order>
     */
    public function loadOrders(int $customerId): array

    /** @var list<int> */
    private array $ids = [];
```
Recommendation:  every function and every class gets a doc block. The AI
                 writes and updates them, so the owner has no upkeep and
                 still gets a clear description. Undefined data
                 structures (like a plain `array`) and public properties
                 get a slim doc block too. Structures may skip the
                 purpose, but they show their shape with the official
                 syntax, e.g. `@var list<int>`.
                 Trivial one-liners, such as simple getters, get a slim
                 doc block with the headline only.
If it does not fit: use the doc standard of the language (e.g. JSDoc or
                 TSDoc, Python docstrings). Where the language already
                 states the shape in its types, the doc block does not
                 need to repeat it.

### Layout of a doc block
Purpose:         every doc block has the same layout, so the important
                 facts are always in the same place and can be scanned
                 quickly in the editor's hover view.
Example:
```
    /**
     * Changes the email address of a user.
     *
     * The new address is checked before it is saved. An address that
     * is already in use is rejected.
     * ___
     * ||||
     * |-|-|-|
     * |`Reads` |→| `users` table |
     * |`Writes`|→| `email` of one user |
     * |`Fails` |→| `false` if the address is invalid or taken |
     * |`Tag`   |→| `Side effect` |
     * ___
     * @param int $userId ID of the user.
     * @param string $email New email address.
     * @return bool `true` if the address was saved.
     * @throws PDOException If the database cannot be reached.
     */
```
Recommendation:  this layout, from top to bottom:
                 1. Headline: one short descriptive sentence. Required.
                 2. An empty line, if a description follows.
                 3. Description: more detail, what to watch out for,
                    special behavior, or a usage example if the function
                    is not self-explanatory. Optional.
                 4. Lookup table, framed by a separator line above and
                    below: quick facts as key and value. Which keys
                    exist depends on the project (e.g. `Reads`,
                    `Writes`, `Fails`). `Tag` is a universal key for
                    quickly assigning a property (e.g. `Pure`,
                    `Side effect`). Optional. Use it only when it adds
                    real information, such as side effects or error
                    cases. Without a table, a single separator line
                    divides the text from the standard tags.
                 5. The standard tags: parameters, return value,
                    exceptions.
                 Use the full layout for public functions. For private
                 ones it may be slimmed down.
                 Put keywords in the headline and description in
                 backticks (inline code), so they stand out.
If it does not fit: use `___` or `<hr>` as the separator, whichever the
                 editor renders. Use a table for the lookup, or a bullet
                 list where tables are not rendered. Use the standard
                 tags of the language's doc format.

## 5. Comments

### Look of section comments
Purpose:         section comments mark the named sections of the code
                 (see Code Mode, Sections). They should look calm and
                 slightly dimmed, yet clearly different from ordinary
                 comments, so they read like headings without getting
                 in the way.
Example:
```
    //- Skip users without a confirmed email address. -||
```
Recommendation:  start with `//-`, end with `-||`, and put one short
                 descriptive sentence in between. No loud decoration
                 such as rows of stars or dashes. With Better Comments
                 (see below), the `-` tag shows them dimmed and in
                 italics.
If it does not fit: use the line comment of the language with the same
                 marks, e.g. `#- ... -||` in Python or shell scripts.
                 If a linter or formatter requires a space after the
                 comment sign, adjust its rule for these marks (also
                 `//!` below), so it does not break them. This applies
                 with or without Better Comments.

### Notes and open points
Purpose:         notes for later must stand out at once, so they are
                 not forgotten between sections.
Example:
```
    //! TODO: Cache the result once the format is stable.
```
Recommendation:  start with `//!`, followed by a keyword such as
                 `TODO:`. With Better Comments, the `!` tag shows them
                 bold and highlighted.
If it does not fit: use the line comment of the language with the same
                 mark, e.g. `#! TODO:`. Where `#!` has a special meaning
                 (a shebang in the first line of a script), never use it
                 in the first line. For linters, see Look of section
                 comments.

### Better Comments
Purpose:         with many comments, code stays readable only if the
                 kinds of comments look different. This extension colors
                 comments by a tag right after the comment sign.
Example:         Better Comments by Aaron Bond, for VS Code and
                 JetBrains IDEs:
                 https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments
                 https://plugins.jetbrains.com/plugin/10850-better-comments/
Recommendation:  check the editor in {{DEV_STACK}} first. Then install
                 the extension and add the two tags below. In VS Code
                 and its forks (e.g. Cursor), they go into the user
                 settings (`better-comments.tags`). In JetBrains IDEs,
                 the plugin is configured in the IDE settings instead,
                 with the same tags and styles. Offer to help with this
                 during setup.
Setup-Example (VS Code):
```jsonc
    {
        "tag": "-",                     // a comment must start with `//-`
        "color": "#3F6B21",
        "strikethrough": false,
        "underline": false,
        "backgroundColor": "transparent",
        "bold": false,
        "italic": true
    },
    {
        "tag": "!",                     // a comment must start with `//!`
        "color": "#BB86C0",
        "strikethrough": false,
        "underline": false,
        "backgroundColor": "transparent",
        "bold": true,
        "italic": false
    }
```
If it does not fit: setting this list may replace the extension's
                 default tags. Keep any default tags the owner wants by
                 adding them to the list as well. Colors can be adjusted
                 to the editor theme.