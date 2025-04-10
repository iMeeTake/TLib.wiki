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
    maven { url = "https://api.modrinth.com/maven" }
}
```

Then add the dependency in dependencies:
```groovy
dependencies {
    modImplementation("maven.modrinth:tapi:version") // version = 1.0.0-1.21.1, 1.2.3-1.21.5 etc.
}
```

