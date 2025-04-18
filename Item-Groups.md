# Item Groups

TLib provides a clean way to create custom creative tabs using `TItemGroupBuilder`.  
You can set an icon, a localized name, and choose which items appear in the group.

---

## 🗂️ `TItemGroupBuilder`

Start with:

```java
TItemGroupBuilder.create("group_id")
```

This defines the internal ID of the group (e.g. yourmodid:group_id).

## ✨ Example
```java
public static final ItemGroup ITEM_GROUP = TItemGroupBuilder.create("my_tab")
    .icon(ModItems.RUBY)
    .add(ModItems.RUBY)
    .add(ModItems.RUBY_SWORD)
    .buildAndRegister();
```

## ✅ Required Options
### 🎯 .icon(...)

Sets the icon shown in the creative inventory tab.
```java
.icon(ModItems.RUBY)
```


## 🧩 Optional Options
### ➕ .add(...) and .items(...)
Adds items to this creative tab.
```java
.add(ModItems.RUBY)
.items(ModItems.RUBY_SWORD, ModItems.RUBY_AXE)
```
You can call .add() multiple times, or add many items at once.

## 🏁 Finish with .buildAndRegister()
```java
ItemGroup group = TItemGroupBuilder.create("weapons")
    .icon(ModItems.RUBY_SWORD)
    .items(ModItems.RUBY_SWORD, ModItems.RUBY_AXE)
    .buildAndRegister();
```
This registers the group in the creative inventory.


## 🌍 Localization

TLib automatically generates the localization key for your tab based on the ID you pass to .create(...).

For example:
```java
TItemGroupBuilder.create("weapons")
```

This creates the translation key:

```
itemGroup.yourmodid.weapons
```

Add it to your en_us.json like this:
```json
"itemGroup.yourmodid.weapons": "My Weapons"
```


## ✅ Done!
You now have a custom creative tab — clean, localizable, and fully registered through TLib.