# Getting Started

Welcome to TLib (Take's Lib)!  
This page will help you get started with using the library in your Fabric mod.

---

## ⚙️ Requirements

- Fabric Loader
- Fabric API
- Java 17 or higher

---

## 📦 1. Add TLib to your build.gradle

TLib is available on **Modrinth Maven**.  
Add this to your `repositories` section:

```groovy
repositories {
	maven {
		name = "iMeeTake GitHub Maven"
		url = "https://raw.githubusercontent.com/iMeeTake/tlib-maven/main/"
	}
}
```

Then add the dependency in dependencies:
```groovy
dependencies {
   modImplementation("com.imeetake:tlib:version") // version = 1.0.0-1.21.1, 1.2.3-1.21.5 etc.
}
```


## 🧠 2. Initialize the library

TLib requires you to specify your mod ID at runtime.
Do this once in your main mod initializer:

```java
import com.imeetake.tlib.TContext;

public class MyMod implements ModInitializer {
    public static final String MOD_ID = "mymod";

    @Override
    public void onInitialize() {
        TContext.init(MOD_ID); // Required!

        // Optionally, call your item init here
        ModItems.init();
        ModItemGroups.init();
    }
}
```


## ✅ That’s it!
You can now use TLib's builders to define items, tools, weapons, and item groups —
without boilerplate, without version-specific hacks.

Use menu to explore the available builders!

