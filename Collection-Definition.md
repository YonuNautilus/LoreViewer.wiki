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


## Example (Not yet modified for collection definitions)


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