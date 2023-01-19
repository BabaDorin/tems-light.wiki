# TEMS Functional Requirements

## Asset storage

TEMS must offer capabilities for storing and manipulating information about the asset inventory of an organization. The system is expected to be flexible enough so that it could handle different types of asset categories, not only IT. As part of ensuring this level of flexibility, the organization, after being onboarded into the system, will be able to define which assets are going to be stored into the system.

Some of the examples below will include an airplane beside some common IT assets just to keep in mind the flexibility aspect of the system.

As for now, these are the collections related to asset storage:
- Types (Ex. Laptop, Printer, Airplane). A type is defined by an unique name per organization, and a set of related attributes. Example: The Laptop type will contains the following properties: Model, CPU, RAM.
- Definitions (Ex: Lenovo Thinkpad, Canon MF743Cdw, Boeing 737). These hold some values for the attributes mentioned above, according to the type.
- Assets (Ex: #LP9932, #PR2001, #ARPL001) Concrete asset record, which has a type, a definition and other asset-related details such as cost, date of purchase or inventory ID. Every inventory asset will have its own record.

## Database and how to store asset info

Types, Definitions and Assets will be separate collections of a NoSQL MongoDB database. There will be no direct relationships between assets, definitions and types as in a relational database.

When an asset is created, the information about its type will be taken from the Types collection and inserted into the asset object. The same goes with definition. The asset object will be saved along with type and definition information copied from types and definitions collections at the moment of creation. The asset object will not contain only the type id or definition id. These are the advantages of having redundant information as for types and definitions for every asset record:
- Faster searching and data querying (joins are not supported by MongoDB. Also, the number roundtrips to the database is reduces as everything which relates to the asset is contained by the asset object itself),
- Change the definition of an asset independently (if the definition of a specific item changes (e.g.: Ram for #LP29093 was changed from 16 to 32) it would be possible to bound this change only to the #LP29093 item, without affecting other laptops sharing the same definition).

Drawbacks
- Duplication
- Explicit handling of relationships (E.g.: If a type is deleted - remove all assets of that type).

## Implementation

Asset entity structure:

````
asset
{
    id: string
    clientId: string
    temsId: string
    uploadedBy: string
    uploadedAt: date
    purchasedAt: date
    description: string
    type: string
    price : object
    {
        amount: number
        currency: string
    }
    definition : object
    {
        name: string
        attributes: array
        [
            {
                attribute: string
                value: string
            }
        ]
    }
}
````

Type structure
````
type
{
    id: guid
    clientId: string
    name: string
    attributes: array
    [
        {
            name: string
            dataType: string
            isRequired: bool
            constraints: object (to be defined later)
        }
    ]
}
````

Definition Structure
````
definition
{
    id: guid
    type: string
    clientId: string
    name: string
    attributes: array
    [
        {
            attribute: string
            value: string
        }
    ]
}
````

### Implementation flows

Only flows that are complex are described as part of implementation flows section

#### Add / Update / Delete Type
Type name must be unique within organization (Unique by name + clientId). An organization can not have two or type records for a single asset type (e.g.: two laptop types).

Upon adding a type, the user must be prompt to provide a set of attributes specific for that type. The set of attributes are stored as array of objects, where each object describes a property. The property metadata includes the name, data type and a constraints object that will be provided as part of other future development phases.

The system must allow adding a type with no attributes (it is a valid scenario).

A type can not be deleted if there are assets of that type registered into the system.

#### Add / Update / Delete definition

Same applies to definitions. Upon creation, the user is prompted to provide values for attributes that correspond to the asset type. Values must be validated against attribute metadata that is described by the type itself
- If the attribute is required, the definition must provide a value for it
- The attribute value must correspond with the data type
- It must comply with attribute constraints (TBD).

#### Add / Update / Delete asset

Upon asset creation, the user will provide all necessary information that related directly to the type: temsId (identification number, also referred to as  inventory number), price, dates etc. except type and definition. For type and definition, the user will pick an existing type and an existing definition that corresponds to that type (E.g.: Laptop (type) - Lenovo Thinkpad (definition)). The backend will expect type id and a definition id for the asset. The steps are described below:
- get asset info, along with type id and definition id
- get type info from the database. Set type to the asset object
- get definition info from the database. Set definition to the asset object
- persist asset object

On update, the user will be able to change definition info. He will be able to add or remove definition attributes for a specific asset, or to change values of existing ones. The backend will receive full asset information. On update the system does not need any type id or definition id. All information is provided as part of the asset itself. However, the definition must be validated to comply with type attribute metadata.

The following asset attributes must be treated as immutable (they can not be updated as part of the update asset flow)
- temsId
- type

Note: id and clientId are immutable by default.

# THE INFORMATION BELOW IS OUTDATED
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
