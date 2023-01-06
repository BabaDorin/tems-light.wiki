# Store inventory items (Assets)

TEMS must offer capabilities for storing information about inventory items. The system will not enforce a pre-defined list of attributes for each item, nor a default parent-relationship schema. These will be configured by system administrators according to the organization's needs.

In order to ensure system's flexibility, it was decided to split the information about items into several tables:

**Items**
- Has an Id (not the same as the inventory number);
- Has a set of pre-defined common attributes for every registered item, such as inventory number or description;
- Has a reference to an Item definition (see the item definition table down below).

**Item Definitions**
- Contains a set of Property-value (specification) pairs (see the Item Specifications table down below);
- Has an item type (See item type table down below)

*Item Specifications**
- Contains a Property-value pair (See the Item Property table down below);

**Item Properties**
- Contains the data type of the property (Only string and bool are going to be supported for Phase 1);

**Item Types**
- Has an identifies (e.g.: Printer, Laptop);
- Has a collection of properties;

![image](https://user-images.githubusercontent.com/32685979/210061492-22815c17-87c7-49da-81af-0d22c808e008.png)

Properties, types, and definitions must be reusable. Once you register a DELL Latitude 58530 laptop, for the following ones the user will pick the previously registered definition for this specific model of laptop. 

Example: Steps of registering a DELL Latitude 5830 laptop
- Add the Laptop type. If the system is new, there is no such item type as 'Laptop' in it. We're free to add it and decide the structure of it. An administrator will add the Laptop item type and set the necessary properties.
- Add properties. Add necessary properties for a laptop, such as Model, CPU etc. Assign these properties to the laptop type. Now the laptop type has model and CPU as properties.
- Add a definition for Dell Latitude. If this is the first ever dell latitude registered into the system, the user will have to create a definition for it. Creating a definition means setting specific values for type's properties (Model and CPU). Now you have Dell Latitude 5830 definition, with Model being Latitude 5830 and CPU - Intel Core i9.
- For each dell latitude from organization's inventory, create a new item and set the previously created definition for it, along with item-specific information such as Inventory number and an optional description.

Please, note that types and definitions are created only once. They do not have to be created each and every time an item is being introduced into the system.

Types and definitions are mutable.

Properties are reusable between types (Printer type will reuse the same Model property as Laptop type).
