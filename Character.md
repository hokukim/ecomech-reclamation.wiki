```mermaid
classDiagram
Character--*Equipment
Character--*Inventory
Inventory "1" --* "*" Item
Equipment--*HeadEquipment
Equipment--*ChestEquipment
Equipment--*LegsEquipment
Equipment--*FeetEquipment
Equipment--*WeaponEquipment
Equipment--*TrinketEquipment
HeadEquipment--|>EquipmentItem
ChestEquipment--|>EquipmentItem
LegsEquipment--|>EquipmentItem
FeetEquipment--|>EquipmentItem
WeaponEquipment--|>EquipmentItem
TrinketEquipment--|>EquipmentItem
EquipmentItem--|>Item
Item--*ItemType

class Character{
    +Name: string
    +Health: int
    +Attack: int
    +Defense: int
    +CreatedDate: DateTime
    +Inventory: List<Item>
    +Equipment: Equipment
    +Speed: int
}

class Equipment{
    +Head: HeadEquipment
    +Chest: ChestEquipment
    +Legs: LegsEquipment
    +Feet: FeetEquipment
    +Weapon1: WeaponEquipment
    +Weapon2: WeaponEquipment
    +Trinket1: TrinketEquipment
    +Trinket2: TrinketEquipment
}

class EquipmentItem{
    +Attack: int
    +Defense: int
}

class Item{
    +Name: string
    +ItemType: ItemType
    +Draw()
}

class ItemType{
    +HeadEquipment
    +ChestEquipment
    +LegsEquipment
    +FeetEquipment
    +HandsEquipment
    +Trinket 
}
```