# Sound Management

TLib includes utilities for playing and managing sounds.

---

## One-time Sound

```java
TClientSoundManager.play(soundEvent, 1.0f);
```

---

## Looped Sound

```java
TClientSoundManager.playLooped(soundEvent, Identifier.of("modid", "loop_id"), 1.0f);
TClientSoundManager.stopLooped(Identifier.of("modid", "loop_id"));
TClientSoundManager.isPlaying(Identifier.of("modid", "loop_id"));
TClientSoundManager.stopAll();
```