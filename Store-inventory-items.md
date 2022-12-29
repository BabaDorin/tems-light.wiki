### Flexible item types
The system must offer capabilities for storing inventory items (such as stationary computers, laptops) in a flexible way.

System administrators and other personnel with privileges must be able to define the schema for each inventory item type, specifying what are the required and optional attributes.

Example: 
Printer:
- Model - string: Mandatory
- Color - bool: Mandatory
- Manufacturer - string: Optional.

These schemas are not hard-coded or pre-defined. Each organization is free to decide what are the attributes for each and every item type.

---
### Child items
An item can have one or more children items. Example: For a stationary computer, the computer itself will be the parent type, while the monitor - child item of the computer, so that they can be kept together as part of a single inventory item.

The parent-child item type relationship is defined by administrators and privileged personnel. 

---

### Unique item identifier (Inventory number)
Each inventory item must have an unique identifier, also referred to as Inventory Number, which must be provided by the user at the moment of registering it into the system. The user is free to decide how the inventory number will look like (e.g.: LP0001 - identifies a laptop, PC022 - identifies a stationary computer, PR021 - identifies a printer).

The system will provide a way to generate inventory numbers as labels that can be downloaded as images. The label will also contain a QR Code with the url to the item's details page. 

---

### Item history

The system must provide capabilities for checking on the item's history. The history of an item contains to whom it was allocated, if it was included in any tickets and other valuable information that could be used for investigation or any other kind of analysis of the item's life cycle.