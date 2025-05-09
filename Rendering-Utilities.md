# Rendering Utilities

TLib gives you access to camera, view mode, and GUI state.

---

## Camera and View

```java
TClientRenderUtils.getCamera();
TClientRenderUtils.getCameraPosition();
TClientRenderUtils.getCameraLookVector();
```

---

## Perspective

```java
TClientRenderUtils.isFirstPerson();
TClientRenderUtils.isThirdPersonBack();
TClientRenderUtils.isThirdPersonFront();
```

---

## HUD and GUI

```java
TClientRenderUtils.isHudVisible();
TClientRenderUtils.isInGUI();
```

---

## FOV

```java
TClientRenderUtils.getFov();
```