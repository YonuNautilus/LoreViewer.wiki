# The Collection Definition

Collection definitions are a template setting out restrictions for and defining what is allowed is a grouping of elements.

Sections are only allowed to contain either types or other collections.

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




## Example (from Types Definition page, not yet changed for Fields)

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