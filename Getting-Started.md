# Getting Started

Welcome to TLib (Take's Lib)!  
This page will help you get started with using the library in your Fabric mod.

---

## ⚙️ Requirements

- Fabric Loader
- Fabric API
- Java 17 or higher

---

## 📦 Add TLib to your build.gradle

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



## ✅ That’s it!
You can now use TLib.

