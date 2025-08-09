# Each MVP milestone outlines the functionality that will be progressively built up
---

### MVP v0.1 - Working Prototype - [Release v0.1.0 Alpha](../releases/tag/v0.1)
- Fields parsed from bullet lists
  - multivalue fields
- Section headers with optional fields
- Top-level collections on # Heading with {collection:Type} tag
- Nested nodes inside collections on ## Heading with {Type} tag
- Paragraph blocks currently stored as a pseudo-field

### MVP v0.2 - Refactor Narrative Storage - [Release v0.2.0 Alpha](../../releases/tag/v0.3)
Move narrative paragraph content out of the fake `summary` attribute and into a dedicated property on each element.

#### Key Design Changes:
`LoreElement` (base class) or a derived base class gains a string `summary` property.
This property stores:
- Any paragraph
- Any non-field ListBlock (e.g. bullet points after a paragraph)
- Quotes or other non-heading, non-field blocks

Attributes specifically do not support narrative (enforced by validator or by parser)

#### Required Parser Behavior:
When parsing a node or section:
- Look for fields first (if allowed)
- Then collect all non-heading blocks into narrative (unless part of a nested element)
- If a second field block appears after narrative begins → throw exception

### MVP v0.3 - Divided nodes - [Release v0.3.0 Alpha](../releases/tag/v0.3)
Nodes should be able to be defined across multiple files. For example, a character may have 3 files which a user prefers to keep divided.
1. The top-level heading should have the same name and same tag
2. Checking for required attributes/sections/subnodes and collections should be done after all parsing.
3. Figure out how merging should occur...
4. Should I instead shift to using IDs, as in a new type of key-value to heading tags?
  - example:
    - main node:
    ````markdown
    # Paula Mer Verdell {Character}
    ...
    ````
    - separated node example 1, different file that may describe additional info that might not fit well or be too extensive to be placed in the main file:
      - uses same heading title and tagged type to merge nodes
    ````markdown
    # Paula Mer Verdell {Character}
    ````
    - separated node example 2, nested node in different file that is used for describing additional info for a character stored in a child/nested node:
      - uses `parent` key-value tag to define the parent node by name
    ````markdown
    # Paula's Wardrobe {collection:Outfit, parent:Paula Mer Verdell}
    ````
    - separated node example 3, non-top-level node with parent tag
    ````markdown
    # Character Wardrobes & Mechs {collection:Wardrobe}
    
    ## Paula's Wardrobe {Outfit, parentID:Paula Mer Verdell}
    ....
    ````

5. User should not need to define node separation in the YAML settings. Will be allowed by default, but a setting could be used to disable it. If parent tags or nodes with the same name on the same level are found, an error should be thrown.

#### Actual Implementation ([tag v0.3](../releases/tag/v0.3))
1. Top-level nodes (on level 1 headings) with the same name and same type tag are merged into a `LoreCompositeNode`.
2. No ParentID, no merging of non-top-level nodes to another node.

This is due to certain complexities that may be resolved in a later MVP, particularly Node linking/referencing

### MVP v0.4 - Nested Node Support & Extended Types - [Release v0.4.0 Alpha](../releases/tag/v0.4)
Support embedded nodes or node collections inside a parent node, and allow defined types to inherit from another
#### Structure Plan:
1. Add interface for INodeContainer
2. Figure out how embedded nodes will be defined. Only one embedded node allowed? Probably. Naming? Can probably use any name, as long as it's of the correct type.
3. Type Inheritance example:
  - Characters, gods, monsters, all need their own types but have similar attributes like name, species, origin etc.
  - Have a base types called being with those common attributes defined.
  - Character type will extend that, and add new attributes/nodes/collections needed specifically for characters.

#### Actual Implementation (of nested (aka embedded) nodes) ([tag v0.4](../releases/tag/v0.4))
1. In YAML, nodes have an additional property `embeddedNodeDefs`
2. Each entry of `embeddedNodeDefs` must have `entryTypeName` matching a defined `LoreTypeDefinition`
3. Each entry may have a `name` as well - if one is defined, the embedded node in markdown must have this name as its heading text (title)
4. If there are multiple embedded nodes defined of the same type, those definitions *must* have a `name`
5. If there are embedded nodes on multiple levels of inheritance of types (ie one for TypeA, one for TypeB, and one for TypeC, where TypeA -> TypeB -> TypeC), the *least abstract* type (TypeC) does not need a `name`, but *all* of the other embedded nodes of its parent type(s) *must* have a name

Holy moly. I implemented it INCORRECTLY the first time around. Felt really good until I realized how badly I had gotten it, had to turn back and establish these rules, new unit tests etc.

### MVP v0.5 - Validator [Release v0.5.0 Alpha](../releases/v0.5)
After parsing, a validation process will occur. This will traverse all nodes, collections, and attributes, ensure that their contents match what is required by their definitions. Errors in validation should show as errors and be marked/described in UI.

### MVP v0.5.1 - Increasing Parsing Efficiency

Parsing markdown files can be pretty slow for a sizeable lore folder. It would be helpful to multithread this functionality. Read a few files at a time, collect all parsed nodes into some collection. After reading all files is done, do node merging (into LoreCompositeNode), and run validation. Validation may need to occur on a single thread for now.

Might want to include a progress bar to show how far along in the folder parsing is.

### MVP v0.5.2 - Basic Parse Error/Validation Error Fixing

In the UI, show parsing and validation errors. Give users an option to open the file to the selected line and give them an opportunity to make changes.

1. Opening a file for fixing can happen through a notepad app (preferably Notepad++, which allows an argument for line number).
   1. If Notepad++ is installed, allow users to select an option to open in NP++ or a popup in LoreViewer. If NP++ is not installed, only open in LoreViewer popup.
2. When a parsed LoreElement is selected, display validation errors. Give users a button to open the file at the line where the error occurred.
3. On the list of parsing errors, click a button for that error to open the file to the line where the error occurred.

### MVP v0.6 - Settings Editor [Release v0.6.0 Alpha](../releases/tag/v0.6)
Users should be able to create and modify the YAML-defined settings in-app.

#### Actual implementation
Though this was a huge pain to implement due to Avalonia's TreeDataGrid being quite limited in 11.1.1 and not a lot of good documentation on it, once I got things working, the implementation was exactly as I'd hoped.

Editor page has a left side hierarchical tree grid containing each definition in the settings file, properly displays inheritance, allows users to change values but only within certain bounds (ie, letting an inherited collection change its entry type to a type that is a SUBtype of the parent collection, disallowing the creation of looping type inheritance).

When user is ready to save, an additional dialog appears that shows all the diffs between the original deserialized YAML and the new serialized YAML. Added a property to lore settings that allows users to turn on or off pruning for serialization (stops the writing of inherited properties that are not modified by the child type or field or whatever).

### MVP v0.7 - New Attribute and Tagging System (Release v0.7.0 Alpha](../releases/tag/v0.7)

#### Plan: Field/Attribute MORE OPTIONS
- Allow defining picklists for fields.
- Color field, with a color picker option in UI

#### Actual implementation:
- Added those new field types
- Changes node tags to use HTML instead of curly brackets.
- This should be the last big change in alpha for schema editing.
- No changes to parsed node info.
- Adding landing page for the app

## Future Issues:

### Node Creation

An option to create a new node: select a type, a file location (or default locations for types that could be set in schema settings).
A UI with a place to fill out fields, sections, add stuff to collections, create embedded nodes.
Will need to handle nodes divided among files

### Parsed Node Display Order

Need to determine details:
1. Some kind of list defined in Lore_Settings.yaml?
2. Allow sorting by different types (first by TypeDefinition, then by a Field in that definition?)

### Linking Nodes
Similar to Divided nodes, we should allow a node to have a 'hyperlink' to another node. (will need UI changes, look into [Outsystems WebViewControl](https://github.com/OutSystems/WebView), appears to be Linux compatible)
#### Structure Ideas
- Things like a Glossary file may be useful to have a built-in type for. Lore-specific words can be defined there.
  - allowing a setting to turn on/off linking. While on, instances of the defined terms in the glossary can be marked specially that, when clicked, show a definition or bring you to the glossary OR where the info about the term lives (i.e. Glossary may define FBI as Federal Bureau of Investigation, clicking on it would bring the user to the FBI LoreNode, rather than to the glossary - an optional feature).
- Allowing node titles (character names, etc) to be similarly linkable between 
- May need new node viewing components in UI.

Will this be done during the parsing/validation process? Or be handled when node info is displayed?

### Tab System
Similar to Notepad++, use tabs to keep multiple LoreElements in a quick-access state.
No allowing direct editing at this stage. Still just viewing.

### LoreElement metadata for future direct-editing of markdown files
Metadata would include line number in file, block index (in Markdig MarkdownDocument), file path possibly
#### Structure Ideas
- While parsing, keep a structure, a collection of some kind, with all of the MarkdownDocuments of each file parsed - nodes given an ID associated with each MarkdownDocument. Using block index stored in LoreElement metadata to show info to be displayed.

### Better Node viewing UI

Instead of using the tree view that exists by v0.4, we need a better way - select a node, show all fields w/ attributes in one view, and sections that can be opened up, subnodes and collections that can be opened up, etc.

### Warning and Error Fixing
Somehow, users should be able to select errors and be taken to an interface to allow editing based on the error and its file line number.

### Direct Editing
User can pull up the markdown of a node, or some representation of it, and make direct changes to it in-app.