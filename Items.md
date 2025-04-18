# Items

TLib provides a fluent builder to create and register general items easily — no boilerplate, no manual registry calls.

---

## 🧱 `TItemBuilder`

To create an item, use:

```java
TItemBuilder.create("item_id")
    .yourOptionsHere()
    .build();
```

This will automatically register your item with your mod's ID.\
⚠️ Make sure you called TContext.init(MOD_ID); in your main class!


## ✨ Example
```java
public static final Item MY_ITEM = TItemBuilder.create("my_item")
    .maxCount(16)
    .build();
```
This will create an item with ID yourmodid:my_item, max stack size 16.

## 🧩 Available Options
### 📦 .maxCount(int count)

Sets how many items can be stacked in one slot.
Useful for things like bottles, special materials, tools.
```java
.maxCount(1) // Makes the item unstackable
.maxCount(64) // Default for most items
```


### 💥 .maxDamage(int durability)

Turns the item into a durable item — like tools or armor.
Once added, the item will show a durability bar and lose "damage" when used.
```java
.maxDamage(128) // 128 uses
```
> 💡 **Note:** This doesn't make the item a tool — it just gives durability to any item.


### 🏁 Final step: .build()

Always end with .build() — this creates the item and registers it for you:
```java
Item item = TItemBuilder.create("gem")
    .maxCount(32)
    .build();
```
You don’t need to call Registry.register() manually — TLib does that internally.


## ✅ That’s it!
You now know how to create and register simple items with TLib.