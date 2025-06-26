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