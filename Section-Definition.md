# The Section Definition

Sections are a unit of information - larger in concept than a Field, and able to contain Fields itself, and even subsections

Types can be used to define necessary textual or narrative information, or attributes that require a larger description that a field.

Sections are good for things like: Original Story on a Character; Core Mission on a Religion, Organizational Structure on an Organization

## Properties

Section Definitions have two properties, Freeform and required.

When a Section has required as true, the markdown must have that section defined (assuming the parent exists). So if section called Origin Story is not required, but its subsection Early Life is required, the associated type, when used in markdown, will only require Early Life if Origin Story is written in that markdown. If a required section is missing, a validation error is raised.

Sections also have a Freeform switch. When true, no fields are allowed, but all text, including lists (which is how fields are defined) will be lumped into that section's text contents. While this removes the ability for the Section to have fields, it does allow lists of information that aren't fields to be interpreted as next, if the user desires.

## Valid Contents

- [Fields](Field-Definition)
  - Short descriptive elements (if section is NOT freeform)
- [Sections](Section-Definition)
  - Subsections: Longer descriptive elements, more loosely defined

## Example (TODO: NOT YET WRITTEN FOR SECTION DEFINITIONS)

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