# Environment Queries

TLib provides access to current weather, biome, and time info.

---

## Weather

```java
TClientEnvironment.isRaining();
TClientEnvironment.isThundering();
TClientEnvironment.getRainStrength(tickDelta);
```

---

## Biome

```java
TClientEnvironment.getCurrentBiome();
```

---

## Sky and Time

```java
TClientEnvironment.isNight();
TClientEnvironment.isInOpenSky();
```