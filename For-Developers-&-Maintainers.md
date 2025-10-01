# The best thing since sliced bread!

Reactive Music's API and SPI are designed to be:
* Practical
* Easy to Use
* Minecraft Version Agnostic
* Understandable

---

## The API → Adapter → Bridge → Mirror pattern.

**Write once, stay stable.**
Plugins build against a clean API that never changes when Mojang shuffles names. Only Reactive Music's internals ever touch Minecraft’s obfuscated classes.

**Four simple layers:**

1. **API (the promise)**

   * Lightweight interfaces.
   * Only simple, universal types.
   * What plugin developers see and trust.

2. **Mirror (the blueprint)**

   * Internal interface shaped like the underlying Minecraft class.
   * Defines exactly what is pulled through.

3. **Bridge (the translator)**

   * Wraps the real Minecraft object.
   * Delegates to fields and methods using normal calls or Mixins.

4. **Adapter (the converter)**

   * Turns the Bridge into the stable API.
   * Handles any type conversions (e.g. `World` → `MinecraftWorld`).

**The pipeline:**

```
Minecraft internals → Bridge/Mirror → Adapter → Clean API → Plugin
```

**The payoff:**

* **Plugins never break** when mappings change.
* **Safety first** through stable exposure.
* **Updating is painless**—only Bridges/Adapters get recompiled.

In short: this pattern is our shield against Minecraft churn. Plugins stay stable, the codebase stays maintainable, everyone wins.

---

Here’s a version aimed squarely at plugin developers:

---

## For Plugin Developers

**No Minecraft headaches.**
You never touch `net.minecraft.*` classes, Yarn mappings, or obfuscated names. Our API shields you from all of that.

**What you get:**

* **Clean, stable interfaces** with plain Java types.
* **Guaranteed compatibility** across Minecraft versions—your plugin keeps running even when Mojang renames internals.
* **Type-safe access** to exactly the data you need, without fragile reflection or hacks.

**How it works (under the hood):**

* We maintain an Adapter + Bridge layer that talks to the messy Minecraft classes.
* If Yarn names change, we fix those layers.
* Your plugin never sees it, never breaks.

**Your job:**
Write against the API. Publish your plugin. Stop worrying about Minecraft updates.

**Our job:**
Keep the adapters updated so your plugin just works.

---

Here’s the maintainer-focused pitch:

---

## Why maintainers benefit from the API → Adapter → Bridge → Mirror pattern

**Contain the blast radius.**
When Yarn or Mojang shuffle names, only the Bridge/Adapter layer needs patching. The SPI you publish never changes, so your ecosystem of plugins stays intact.

**Maintainer advantages:**

* **Single update point.** All Minecraft dependencies live in one place (bridges). Fix once, recompile, done.
* **Stable API surface.** No leaking `net.minecraft.*` into plugin code means no cascade of breakage.
* **Predictable evolution.** You can add new API methods with defaults, without rewriting every plugin.
* **Cleaner separation.** Core mod logic focuses on gameplay. Bridges handle MC internals. Plugins consume the SPI.

**Net effect:**
Upgrading mappings goes from a painful ecosystem-wide refactor to a single-module adjustment. You control the surface area, you keep plugins safe, and you cut maintenance overhead dramatically. The Reactive Music developer experience will be like no other - clean & unbreakable.

