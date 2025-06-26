# The Type Definition

Types are the primary unit of the schema domain. A Type is a template for a kind of lore element.

Types can be used to define the structure of a character, location, organization, faction, story arc, timeline event, spell, religion, class -- anything that will need to be used multiple times to keep a consistent setup between elements of that type.

## Properties

Type currently has only one property in itself, `extends`. The value for this property should be the name for another Type definition. This sets up a relationship of inheritance, where one Type extends from, or inherits definitions from a parent Type.

For example, one may want to have different types of items that share a set of common fields or sections, like a Name field and an Origin section. The Item type would be defined with these. Then they may define types extending from that like Weapon, Potion, Trinket.

Each of these Types that extend Item will have the Name field and Origin section, but they can also have their own contents as well - Weapon may need a Weapon Type field that Potion and Trinket do not need, or Trinket may have a Collection of Enchantments that the other don't need.

The other properties for Type are simply lists of [other definitions](##Valid-Contents)

## On Inheritance

Inheritance may be a little tricky, and unfortunately could be subject to change. In the settings YAML by default, inherited definitions are not saved to the file if the child inheriting them has not altered them. This can be turned on or off in settings with the `EnableSerializationPruning` property. True means to trim unaltered inherited properties, false is to keep it all in the YAML.

Inherited definitions can be altered? Yes. We'll see how well this plays out down the road, but I have allowed it for now.

### Inherited Type's Properties
This means that if Type Weapon inherits field Name from its parent type Item, Weapon may change the style of the Name field to be Mutlivalue instead of the default single value.

Inherited collections and embedded nodes may also have their contained types changed, but only to types that extend the base contained type.
If Type Magical Item extends Item and has a collection of Enchantment, and Weapon extends Magical Item, it will inherit Magical Item's collection of Enchantment. Then, if a type Weapon Enchantment is defined that extends Enchantment, we can change Weapon's collection contained-type to Weapon Enchantment, because Weapon Enchantment is a type of Enchantment.

## Valid Contents:

- [Fields](Field-Definition)
  - Short descriptive elements
- [Sections](Section-Definition)
  - Longer descriptive elements, more loosely defined
- [Collections](Collection-Definition)
  - Sets of other elements
- [Embedded Nodes](Embedded-Node-Definition)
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