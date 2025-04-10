# Items

TAPI provides a fluent builder to create and register general items easily — no boilerplate, no manual registry calls.

---

## 🧱 `TItemBuilder`

To create an item, use:

```java
TItemBuilder.create("item_id")
    .yourOptionsHere()
    .build();
```

This will automatically register your item with your mod's ID.

⚠️ Make sure you called TContext.init(MOD_ID); in your main class!