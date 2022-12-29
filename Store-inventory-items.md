# Store inventory items

### Flexible item types
The system must offer capabilities for storing inventory items (such as stationary computers, laptops) in a flexible way.

System administrators and other personnel with privileges must be able to define the schema for each inventory item type, specifying what are the required and optional attributes.

Example: 
Printer:
- Model - string: Mandatory
- Color - bool: Mandatory
- Manufacturer - string: Optional.

These schemas are not hard-coded or pre-defined. Each organization is free to decide what are the attributes for each and every item type.

### Child items
An item can have one or more children items. Example: For a stationary computer, the computer itself will be the parent type, while the monitor - child item of the computer, so that they can be kept together as part of a single inventory item.

The parent-child item type relationship is defined by administrators and privileged personnel. 