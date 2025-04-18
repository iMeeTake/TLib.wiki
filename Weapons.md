# Weapons

TLib allows you to create and register swords using `TWeaponBuilder`.  
Swords are melee weapons that use tool materials and apply attack attributes just like tools.

You don’t need to subclass `SwordItem` or mess with attribute modifiers — TLib handles it for you.

---

## 🗡️ `TWeaponBuilder`

Start with:

```java
TWeaponBuilder.sword("your_id", ToolMaterials.IRON)
```

## ✨ Example
```java
public static final Item RUBY_SWORD = TWeaponBuilder.sword("ruby_sword", ToolMaterials.DIAMOND)
    .damage(10)
    .attackSpeed(-2.0f)
    .build();
```

## ✅ Required Options
### 🔪 .damage(int value)
Sets the base attack damage of the sword (added to material damage):
```java
.damage(7)
```

### 💨 .attackSpeed(float value)
Sets how fast the sword can be used again.
Minecraft uses negative values.
```java
.attackSpeed(-2.4f)
```
> 💡 Note: Less negative = faster swing.

## 🏁 Finish with .build()

Complete the builder with:
```java
Item sword = TWeaponBuilder.sword("my_sword", ToolMaterials.IRON)
    .damage(7)
    .attackSpeed(-2.4f)
    .build();
```
This automatically registers the item using your mod's namespace.

## ✅ Done!
Now you can add swords to your mod in just a few lines — with zero boilerplate.