# The Schema Domain / Settings Domain

The schema domain is the first conceptual layer of LoreViewer. The schema file is in YAML format and comprises a set of Definitions which declare how certain elements of markdown are parsed and displayed.

The kinds of definitions are as follows

- [Type](#the-type-definition)
- [Field](#the-field-definition)
- [Section](#the-section-definition)
- [Collection](#the-collection-definition)
- [Embedded Node](#the-embedded-node-definition)

---
---

# The Type Definition

Types are the primary unit of the schema domain. A Type is a template for a kind of lore element.

Types can be used to define the structure of a character, location, organization, faction, story arc, timeline event, spell, religion, class -- anything that will need to be used multiple times to keep a consistent setup between elements of that type.

## Properties

Type currently has only one property in itself, `extends`. The value for this property should be the name for another Type definition. This sets up a relationship of inheritance, where one Type extends from, or inherits definitions from a parent Type.

For example, one may want to have different types of items that share a set of common fields or sections, like a Name field and an Origin section. The Item type would be defined with these. Then they may define types extending from that like Weapon, Potion, Trinket.

Each of these Types that extend Item will have the Name field and Origin section, but they can also have their own contents as well - Weapon may need a Weapon Type field that Potion and Trinket do not need, or Trinket may have a Collection of Enchantments that the other don't need.

The other properties for Type are simply lists of [other definitions](#valid-contents)

## On Inheritance

Inheritance may be a little tricky, and unfortunately could be subject to change. In the settings YAML by default, inherited definitions are not saved to the file if the child inheriting them has not altered them. This can be turned on or off in settings with the `EnableSerializationPruning` property. True means to trim unaltered inherited properties, false is to keep it all in the YAML.

Inherited definitions can be altered? Yes. We'll see how well this plays out down the road, but I have allowed it for now.

### Inherited Type's Properties
This means that if Type Weapon inherits field Name from its parent type Item, Weapon may change the style of the Name field to be Mutlivalue instead of the default single value.

Inherited collections and embedded nodes may also have their contained types changed, but only to types that extend the base contained type.
If Type Magical Item extends Item and has a collection of Enchantment, and Weapon extends Magical Item, it will inherit Magical Item's collection of Enchantment. Then, if a type Weapon Enchantment is defined that extends Enchantment, we can change Weapon's collection contained-type to Weapon Enchantment, because Weapon Enchantment is a type of Enchantment.

## Valid Contents

- [Fields](#the-field-fefinition)
  - Short descriptive elements
- [Sections](#the-section-sefinition)
  - Longer descriptive elements, more loosely defined
- [Collections](#the-collection-definition)
  - Sets of other elements
- [Embedded Nodes](#the-embedded-node-definition)
  - A single element within this type


## Example

Here is what a Lore_Settings.yaml file may look like from the above example.

```yaml
types:
  - name: Item
    fields:
      - name: Name
      - name: Owner
    sections:
      - name: Origin
      - name: Description

  - name: Magical Item
    extends: Item
    collections:
      - name: Enchantments
        entryTypeName: Enchantment

  - name: Weapon
    extends: Magical Item
    fields:
      - name: Name
        style: Multivalue
      - name: Damage Points
      - name: Weapon Type
    collections:
      - name: Enchantments
        entryTypeName: Weapon Enchantment


  - name: Enchantment
    fields:
      - name: Name
      - name: Effect

  - name: Weapon Enchantment
    extends: Enchantment
```
---
---


# The Field Definition

Fields are the short descriptive units of the schema domain that are applied to higher-level lore elements.

Fields are used to define the simple attributes that describe types or sections. Fields can be used for things like: Name, Species, or Age on a Type like Character; Head Temple Location, Number Of Followers, or Colloquial Names on a Type like Religion. 

## Properties

Fields have these significant properties:

### Cardinality (Property `cardinality`)

| Cardinality | Uses | Example |
|-------------|------|---------|
| `SingleValue` *Default* | Attributes defined by this field definition can have only one value | You don't really need an example for this, do you? |
| `MultiValue` | Attributes Defined by this field definition can list multiple values (as nested list items in markdown) | In markdown, Aliases is Multivalue:<br/><br/>`# Crognor The Headless <node type="Character"/>`<br/>`- Name: Crognor`<br/>`- Aliases:`<br/>`  - Jimmy`<br/>`  - Dummy`|

### Content Type (Property `ContentType`)

| Content Type | Uses |
|-|-|
| `String` *Default* | A string of text, no special parsing |
| `Color` | A color as a hex code with name (ex: #FFFFFF Plain White) |
| `Number` | A simple scalar numerical value |
| `Quantity` | A number with units (like distance, velocity, pressure, angle, temperature) |
| `Date` | A date (day, month, year). Default format is dd/mm/yyyy |
| `DateRange` | A value with a start date/time to an end date/time |
| `PickList` | A value selected from a user-defined list (like a list of species or classes) |
| `ReferenceList` | A reference to another node in the lore library |

### Input Structure (Property `structure`)

| Input Structure | Uses | 
|-|-|
| `Normal` *Default* | Nothing to note, just a field that defined an attribute with value(s) | |
| `Textual` | Parses attribute values written by user as JUST text, does not bother with `contentType`. All nested markdown list items are lumped into the value string |
| `NestedValues` | This field does not define an attribute with a value or multiple values. Instead, this field acts as a container for other fields. |

### Numeric Type (Property `numericType`)

Applies only to fields with `contentType` `number`

| Numeric Type | Uses |
|-|-|
| `Natural` *Default* | A positive integer |
| `Integer` | An integer, negative or positive |
| `Float` | A fractional number, negative or positive |

### Quantity Unit Type (Property `quantityUnitType`)

Applies only to field with `contentType` `quantity`

| Quantity Unit Type | Uses |
|-|-|
| `length` | |
| `mass` | |
| `velocity` | |
| `acceleration` | |
| `timeduration` | |
| `angle` | |
| `temperature` | |
| `pressure` | |


When a field has `required` as true, the markdown must have that field defined (assuming the parent exists). So if field Appearance is not required, but its nested field Height *is* required, the associated type, when used in markdown, will only require Height *if* Appearance is written in that markdown.
If a required field is missing, a validation error is raised.

Fields have a property `style` which describe how the associated attribute in markdown can be formatted or what it can contain.

| Stlye | Uses | Example |
|-------|------|---------|
| `SingleValue` (default) | Basic, single values (like a full name, date of birth) | Don't need to declare `style: SingleValue` in yaml, since this is the default |
| `Mutltivalue` | Multiple values, like aliases, notable catchphrases | In markdown, Aliases is Multivalue:<br/><br/>`# Crognor The Headless {Character}`<br/>`- Name: Crognor`<br/>`- Aliases:`<br/>`  - Jimmy`<br/>`  - Dummy` |
| `Textual` | Can be written in markdown as nested values, multiple values, single values, or just text, and it will all be condensed into a single textual value | In the above sample, if Aliases is set to style `Textual`, instead of a list of strings, you get a single string for those two list subitems as they appear in markdown |
| `NestedValues` | This field does not have a value itself, but instead contains other fields | I like to use `NestedValues` for an Appearance field, which would contain numerous fields for different elements of an appearance, like hair, size, etc |
| `PickList` | Allows only values on a user-defined list | Great for limiting field (such as Species) values to a set list |

The `contentType` property determines what *kind of information* can be given as a value for the field's attribute (in your lore markdown file), and determines how the content of the parsed markdown will be displayed in-app. Content type does not have an effect for fields of style `NestedValues` or `Textual`. For now, picklists do not support content types other than strings of text.

| Content Type | Uses | Example |
|--------------|------|---------|
| `String` (default) | Any kind of text. Most fields will use the string content type | `- Name: Crognor` |
| `Color` | A color, given as a hex code, but may optionally be given a name as well for reference only | `- Slime Color: #00FF00 (Straight up green)` |
| `Number` | An integer or floating-point value. Values must be numeric (digits, periods and commas only) (Hex values MAY be supported in the future) | `- Kill Count: 7.5` |
| `Quantity` | A number with units | `- Top Speed: 3 kmph` |
| `Date` | A date (day, month, year). Default format is dd/mm/yyyy | `- Date of Emergence: 15/05/2016` |
| `Timespan` | A length of time (default .NET format `d.hh:mm:ss.fffffff`). I plan to support formats like `1 day, 3 hours` or `2h 30m` | `- Record Time of Holding Breath: 2:01:32` |

## Valid Contents:

- [Fields](#the-field-definition)
  - Short descriptive elements (for fields with `style: NestedValues` only!)

## On field definition inheritance

A field from a parent type is inherited by any types extending that parent type. The extending type can override its inherited field definition, with some caveats.

If the parent field's style is `SingleValue` (the default), the inherited field can override as `MultiValue` or `Textual`.

Otherwise, the inherited field cannot override style.

Inherited fields cannot override the `contentType` property.



## Example (TODO: CREATE FIELD YAML SAMPLE)

Here is what a Lore_Settings.yaml file may look like from the above example.

```yaml

```

---
---


# The Section Definition

Sections are a unit of information - larger in concept than a Field, and able to contain Fields itself, and even subsections

Types can be used to define necessary textual or narrative information, or attributes that require a larger description that a field.

Sections are good for things like: Original Story on a Character; Core Mission on a Religion, Organizational Structure on an Organization

## Properties

Section Definitions have two properties, Freeform and required.

When a Section has required as true, the markdown must have that section defined (assuming the parent exists). So if section called Origin Story is not required, but its subsection Early Life is required, the associated type, when used in markdown, will only require Early Life if Origin Story is written in that markdown. If a required section is missing, a validation error is raised.

Sections also have a Freeform switch. When true, no fields are allowed, but all text, including lists (which is how fields are defined) will be lumped into that section's text contents. While this removes the ability for the Section to have fields, it does allow lists of information that aren't fields to be interpreted as next, if the user desires.

## Valid Contents

- [Fields](#the-field-definition)
  - Short descriptive elements (if section is NOT freeform)
- [Sections](#the-section-definition)
  - Subsections: Longer descriptive elements, more loosely defined

## Example (TODO: CREATE SECTION DEFINITION YAML SAMPLE)

Here is what a Lore_Settings.yaml file may look like from the above example.

```yaml

```

---
---


# The Collection Definition

Collection definitions are a template setting out restrictions for and defining what is allowed is a grouping of elements.

Collections are only allowed to contain either types or other collections.

Collections are useful for things like: Inventory on a Character type; Locations in an Organization; Timeline Events on anything, really; or my favorite, Wardrobe on a Character (which contains Collections of Purpose, which in is a Collection of Outfit.

## Properties

The properties on a Collection are very specific and must be used carefully to avoid errors. These properties are `entryCollection`, `entryCollectionName`, and `entryTypeName`, and `required`, which functions the same as `required` on Fields and Sections.

The three `entry` properties are mutually exclusive. If multiple of these are found on a Collection definition, an error will be raised.


| Property | Value | Uses | Example |
|----------|-------|------|---------|
| `entryTypeName` | The name of an existing Type definition | Used for Collections that contain lore elements of a Type (ie nodes) | A character's "inventory" collection of Type Item |
| `entryCollectionName` | The name of an existing Collection definition (cannot be the name of a locally defined collection, more on that later) | Used for collections of collections | Like the example above, if Purpose is a 'globally defined' collection of type Outfit, and Wardrobe is a collection of Purpose, Wardrobe has `entryCollectionName: Purpose` |
| `entryCollection` | A new Collection Definition | used for collections that don't need to be used by other types (still can be used by inheriting types) | In practice, the Wardrobe collection actually contains locally defined collection Purpose, which is a collection of Type Outfit |

### On 'locally-defined' vs 'globally-defined' collections

As of v0.6 (and beyond, until otherwise specified):

In the context of LoreViewer schema (Lore_Settings.yaml), global and local definition applies only to Collection definitions.

Consider this example settings file:

```yaml
types:
  - name: Character
    collections:
      - name: Inventory
        entryTypeName: Item
      - name: Wardrobe:
        entryCollection:
          - name: Purpose
            entryTypeName: Outfit
      - name: Adventure Timelines
        entryCollectionName: Timeline

  - name: Item
  - name: Outfit
  - name: TimelineEvent

collections:
  - name: Timeline
    entryTypeName: TimelineEvent
```

In the above, we define in the settings (i.e. 'globally':
- 4 Types
  - Character
  - Item
  - Outfit
  - TimelineEvent
- 1 Collection
  - Timeline, which contains TimelineEvents


There is only one globally defined collection, Timeline.

Note that each collection defined WITHIN A TYPE are considered Locally Defined. This means Character's Collections Inventory, Wardrobe, and Adventure Timelines are considered local to Character (and any Types that extend Character).
In current schema rules, Character cannot have a collection that is simply a globally defined one. It would be nice to have, but it is not yet supported.

So why have globally defined collection definitions?

Imagine a lore file (markdown) that acts as a timeline record. The top level heading would be tagged as Timeline (a globally defined collection), and would contain subheadings that are parsed as type TimelineEvent. The resulting parsed collection is not attached to any other lore element: it is a standalone collection of events that is not and should not be a child of any other lore element like a character.


## Examples (TODO: CREATE COLLECTION DEFINITION YAML & MARKDOWN SAMPLES)

### Schema sample
```yaml

```

### Markdown sample
```markdown

```


---
---


# The Embedded Node Definition

Embedded Nodes are a unique unit of lore. Similar to Collections, they are a template setting out restrictions for and defining not a grouping of lore elements, but a *single* lore element nested within another.

Embedded nodes are only allowed to be of a type (meaning in markdown, they allow only a lore element of a specified type to fill their purpose).

Embedded nodes are kind of like a Section in that they contain info, but instead of just having fields and text, embedded nodes are a whole new lore element with its own fields, sections, collections, and even embedded nodes.

Embedded nodes are useful for things like: A Familiar on a Witch type; A Staff on a Wizard type, or a Leader (of type Character) on a Religion type.

## Properties

The properties on an Embedded node are fairly simple. Like collections, fields, and sections, we have the `required` property.

We also have the `entryTypeName`, just like Collection Definitions, and here it serves the same purpose: clarifying which type of lore element can be embedded.

### On Inheritance and Embedded Node Entry Type:

As of v0.6 (and beyond, until otherwise specified):

In the context of LoreViewer schema (Lore_Settings.yaml), global and local definition applies only to Collection definitions.

Consider this example settings file:

```yaml
types:
  - name: Character
    collections:
      - name: Inventory
        entryTypeName: Item
      - name: Wardrobe:
        entryCollection:
          - name: Purpose
            entryTypeName: Outfit
      - name: Adventure Timelines
        entryCollectionName: Timeline

  - name: Item
  - name: Outfit
  - name: TimelineEvent

collections:
  - name: Timeline
    entryTypeName: TimelineEvent
```

In the above, we define in the settings (i.e. 'globally':
- 4 Types
  - Character
  - Item
  - Outfit
  - TimelineEvent
- 1 Collection
  - Timeline, which contains TimelineEvents


There is only one globally defined collection, Timeline.

Note that each collection defined WITHIN A TYPE are considered Locally Defined. This means Character's Collections Inventory, Wardrobe, and Adventure Timelines are considered local to Character (and any Types that extend Character).
In current schema rules, Character cannot have a collection that is simply a globally defined one. It would be nice to have, but it is not yet supported.

So why have globally defined collection definitions?

Imagine a lore file (markdown) that acts as a timeline record. The top level heading would be tagged as Timeline (a globally defined collection), and would contain subheadings that are parsed as type TimelineEvent. The resulting parsed collection is not attached to any other lore element: it is a standalone collection of events that is not and should not be a child of any other lore element like a character.


## Example (TODO: CREATE EMBEDDED NODE YAML SAMPLE)


```yaml
types:
  - name: Item
    fields:
      - name: Name
      - name: Owner
    sections:
      - name: Origin
      - name: Description

  - name: Magical Item
    extends: Item
    collections:
      - name: Enchantments
        entryTypeName: Enchantment

  - name: Weapon
    extends: Magical Item
    fields:
      - name: Name
        style: Multivalue
      - name: Damage Points
      - name: Weapon Type
    collections:
      - name: Enchantments
        entryTypeName: Weapon Enchantment


  - name: Enchantment
    fields:
      - name: Name
      - name: Effect

  - name: Weapon Enchantment
    extends: Enchantment
```