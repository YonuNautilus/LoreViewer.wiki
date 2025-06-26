# The Field Definition

Fields are the short descriptive units of the schema domain that are applied to higher-level lore elements.

Fields are used to define the simple attributes that describe types or sections. Fields can be used for things like: Name, Species, or Age on a Type like Character; Head Temple Location, Number Of Followers, or Colloquial Names on a Type like Religion. 

## Properties

Fields have two properties, `style` and `required`.

When a field has `required` as true, the markdown must have that field defined (assuming the parent exists). So if field Appearance is not required, but its nested field Height *is* required, the associated type, when used in markdown, will only require Height *if* Appearance is written in that markdown.
If a required field is missing, a validation error is raised.

Fields have a property `style` which describe how the associated attribute in markdown can be formatted or what it can contain.

| Stlye | Uses | Example |
|-------|------|---------|
| `SingleValue` (default) | Basic, single values (like a full name, date of birth) | Don't need to declare `style: SingleValue` in yaml, since this is the default |
| `Mutltivalue` | Multiple values, like aliases, notable catchphrases | In markdown, Aliases is Multivalue:<br/><br/>`# Crognor The Headless {Character}`<br/>`- Name: Crognor`<br/>`- Aliases:`<br/>`  - Jimmy`<br/>`  - Dummy` |
| `Textual` | Can be written in markdown as nested values, multiple values, single values, or just text, and it will all be condensed into a single textual value | In the above sample, if Aliases is set to style `Textual`, instead of a list of strings, you get a single string for those two list subitems as they appear in markdown |
| `NestedValues` | This field does not have a value itself, but instead contains other fields | I like to use `NestedValues` for an Appearance field, which would contain numerous fields for different elements of an appearance, like hair, size, etc |
| `PickList` | NOT YET SUPPORTED.<br/>Allows only values on a user-defined list | Great for limiting field (such as Species) values to a set list |


## Valid Contents:

- [Fields](Field-Definition)
  - Short descriptive elements (for fields with `style: NestedValues` only!)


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