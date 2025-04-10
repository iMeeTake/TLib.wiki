# Tools

TAPI makes it super easy to define and register tools like pickaxes, axes, shovels, and hoes — all using `TToolBuilder`.

You don’t need to extend any classes manually — just choose the type, material, and attributes.

---

## 🛠️ `TToolBuilder`

Start with one of the static factory methods:

```java
TToolBuilder.pickaxe("my_pickaxe", ToolMaterials.IRON)
TToolBuilder.axe("my_axe", ToolMaterials.DIAMOND)
TToolBuilder.shovel("my_shovel", ToolMaterials.GOLD)
TToolBuilder.hoe("my_hoe", ToolMaterials.STONE)
```

Each method creates a tool of the selected type.

## ✨ Example
```java
public static final Item COPPER_PICKAXE = TToolBuilder.pickaxe("copper_pickaxe", ToolMaterials.IRON)
    .damage(3)
    .attackSpeed(-2.8f)
    .maxDamage(200)
    .build();
```

## ⚙️ Required Parameters
### 🔪 .damage(int value)
This sets the base attack damage of the tool.
It is added on top of the damage from the material.
```java
.damage(5)
```

### 💨 .attackSpeed(float value)
Controls how fast the player can use the tool again (cooldown).
Minecraft uses negative values, e.g. -2.8f for a normal pickaxe.
```java
.attackSpeed(-3.0f)
```
>💡 Note: Higher negative value = slower attacks. Less negative = faster.

## 🧩 Optional Options
### 🔧 .maxDamage(int durability)
Sets the durability of the tool — how many times it can be used before breaking.
```java
.maxDamage(512)
```

> 💡 Note: Durability is required for your tool to actually take damage.


## 🏁 Finish with .build()
```java
Item hammer = TToolBuilder.axe("copper_hammer", ToolMaterials.IRON)
    .damage(7)
    .attackSpeed(-2.9f)
    .maxDamage(300)
    .build();
```

This automatically registers the item using your mod ID.

### ✅ Done!
You’ve now built custom tools in one line — with no manual registration, no custom classes, no mess.