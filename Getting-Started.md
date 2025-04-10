# Getting Started

Welcome to TAPI (Take's API)!  
This page will help you get started with using the library in your Fabric mod.

---

## ⚙️ Requirements

- Minecraft **1.21.1** or **1.21.5**
- Fabric Loader
- Fabric API
- Java 17 or higher

---

## 📦 1. Add TAPI to your build.gradle

TAPI is available on **Modrinth Maven**.  
Add this to your `repositories` section:

```groovy
repositories {
	maven {
		name = "iMeeTake GitHub Maven"
		url = "https://raw.githubusercontent.com/iMeeTake/tapi-maven/main/"
	}
}
```

Then add the dependency in dependencies:
```groovy
dependencies {
   modImplementation("com.imeetake:tapi:version") // version = 1.0.0-1.21.1, 1.2.3-1.21.5 etc.
}
```


## 🧠 2. Initialize the library

TAPI requires you to specify your mod ID at runtime.
Do this once in your main mod initializer:

```groovy
import com.imeetake.tapi.TContext;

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
You can now use TAPI's builders to define items, tools, weapons, and item groups —
without boilerplate, without version-specific hacks.

Use menu to explore the available builders!

