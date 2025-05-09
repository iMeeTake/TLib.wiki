# Particle System

TLib provides a powerful API for working with particles.

---

## Spawning

```java
TClientParticles.spawn(effect, x, y, z);
TClientParticles.spawn(effect, x, y, z, dx, dy, dz);
```

---

## Shaped Emission

```java
TParticleEmitter.sphere(effect, x, y, z, radius, count);
TParticleEmitter.cube(effect, minX, minY, minZ, maxX, maxY, maxZ, count);
TParticleEmitter.aabb(effect, box, count);
```

---

## Directional Spawning

```java
TParticleTargeting.spawnTowards(effect, x1, y1, z1, x2, y2, z2, speed);
TParticleTargeting.spawnAway(effect, x1, y1, z1, x2, y2, z2, speed);
TParticleTargeting.spawnUp(effect, x, y, z, speed);
TParticleTargeting.spawnDown(effect, x, y, z, speed);
```

---

## Simple ParticleEffect

Use `TParticleEffectSimple` to wrap simple particle types:

```java
new TParticleEffectSimple(myType);
```

---

## Particle Registration

Create a particle type:

```java
ParticleType<?> type = TParticles.simple("modid", "name");
```

Register a factory:

```java
TParticles.register(type, sprite -> new MyFactory(sprite));
```

Or use a constructor:

```java
TParticles.registerSimple(type, MyParticle::new);
```

---

## Factory Provider

```java
new TParticleFactoryProvider(spriteProvider, (world, x, y, z, dx, dy, dz) -> {
    return new MyParticle(world, x, y, z, dx, dy, dz);
});
```