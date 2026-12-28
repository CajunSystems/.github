# 🌶️ CajunSystems

**Concurrency, effects and durable execution for the JVM, from libraries to a language.**

We started with an actor library for Java. That led to an effect system, a shared log, durable workflows and an AI runtime, and now to **Korvai**, a language where concurrency, actors and supervision are part of the type system.

| Project | What it is | Status |
| --- | --- | --- |
| **[Korvai](https://github.com/CajunSystems/korvai)** | Statically typed, effect-native language for the JVM | 🆕 In active development |
| **[Cajun](https://github.com/CajunSystems/cajun)** | Actor system for Java | On Maven Central |
| **[Roux](https://github.com/CajunSystems/roux)** | Effect system for Java | On Maven Central |
| **[Gumbo](https://github.com/CajunSystems/gumbo)** | Shared, append-only log | On JitPack |
| **[Bayou](https://github.com/CajunSystems/bayou)** | Event-sourced actors on Gumbo | On JitPack |
| **[Boudin](https://github.com/CajunSystems/boudin)** | Durable workflows on Gumbo | Early, build from source |
| **[Catalyst](https://github.com/CajunSystems/catalyst)** | Durable execution for AI work, on Gumbo | Pre-1.0, build from source |
| **[Needle](https://github.com/CajunSystems/needle)** | Embedded hybrid search for Java | Pre-1.0, build from source |
| **[Mirage](https://github.com/CajunSystems/mirage)** | Generative UI framework for React | 0.1 on npm |

---

## 🧵 Korvai: see every effect in the type

<a href="https://cajunsystems.github.io/korvai/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CajunSystems/korvai/main/assets/logo/korvai-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/CajunSystems/korvai/main/assets/logo/korvai-logo.svg" alt="Korvai" width="240">
  </picture>
</a>

A function's type lists the effects it performs, and you choose what handles them. If something can fail, the checker makes you say so:

```koka
fun query(id: Int): Int / {Fail[String]} = if id < 0 { fail("bad id") } else { id }

fun load(id: Int): Int / {Clock} = query(id)
// error: query performs Fail[String], but 'load' allows only {Clock}
```

- **Actors and supervision are ordinary effects.** Supervision is written in Korvai itself, and a restarted actor keeps its address.
- **Handlers are swappable.** Run the same code against the real world or a short test handler, with no mocks.
- **Races are reproducible.** The deterministic runtime tries thousands of schedules and gives you a seed to replay the one that failed.
- **Clusters are built in.** `send`, `ask` and `watch` work between nodes as they do within one.
- **It compiles to JVM bytecode or a native executable.** Native builds need no Java and start in milliseconds.

```koka
property "no lost increments" {
  forAllSeeds(10_000) { seed -> Runtime.deterministic(seed).run { concurrentIncrements() } }
}
```

Try it with JDK 25 or later:

```bash
git clone https://github.com/CajunSystems/korvai.git && cd korvai
./gradlew installDist
build/install/korvai/bin/korvai run examples/counter.krv
```

Korvai is young, and breaking changes are still expected. The name (கோர்வை) is how the silk weavers of Kanchipuram interlock a sari's border with its body: woven apart, joined so that they hold as one cloth.

**[Website](https://cajunsystems.github.io/korvai/)** · **[Get started](https://cajunsystems.github.io/korvai/start/)** · **[Language tour](https://cajunsystems.github.io/korvai/tour/)** · **[Roadmap](https://github.com/CajunSystems/korvai/blob/main/docs/roadmap.md)**

---

## ☕ Java libraries

### [Cajun](https://github.com/CajunSystems/cajun): actors

Message passing instead of locks, on virtual threads. Includes supervision, backpressure, persistent state (LMDB) and a cluster mode. [Documentation](https://cajunsystems.github.io)

```java
Pid greeter = system.actorOf(GreeterHandler.class)
    .withId("greeter")
    .spawn();

greeter.tell(new HelloMessage("World", receiver));
```

### [Roux](https://github.com/CajunSystems/roux): effects

Lazy, composable effects with typed errors (`Effect<E, A>`), fibers, cancellation and swappable capabilities, while staying close to plain Java.

```java
Effect<IOException, String> config = Effect.<IOException, String>suspend(() ->
        Files.readString(Path.of("config.txt")))
    .catchAll(e -> Effect.succeed("default config"))
    .map(String::toUpperCase);
```

---

## 📜 The Gumbo family: the log is the source of truth

**[Gumbo](https://github.com/CajunSystems/gumbo)** is a totally ordered, append-only log. Components rebuild their state by replaying it, so they can crash and restart independently. Store it in memory, in files or in FoundationDB. Three projects build on it:

- **[Bayou](https://github.com/CajunSystems/bayou)**: stateless, stateful, event-sourced and state-machine actors, with supervision trees, death watch, linking, timers and PubSub.
- **[Boudin](https://github.com/CajunSystems/boudin)**: Temporal-like workflows written as ordinary Java methods, with activities, signals, durable timers and child workflows.
- **[Catalyst](https://github.com/CajunSystems/catalyst)**: a runtime that records every model call, tool call and side effect, so an AI task can survive a crash, be replayed exactly, or be forked and compared.

---

## 🤖 Search and UI

- **[Needle](https://github.com/CajunSystems/needle)**: BM25 and vector search, fused in a single embedded Lucene index. Use it as a Java library, a CLI, an HTTP or MCP server, or a Spring Boot starter.
- **[Mirage](https://github.com/CajunSystems/mirage)**: describe a page's intent in Markdown and a model composes it from your own React components. It emits a validated spec, never code, and you lock the result once you like it.

---

## 📦 Installation

The Java libraries need **Java 21+**. Korvai needs **JDK 25+**.

**Maven Central**

```xml
<dependency>
    <groupId>com.cajunsystems</groupId>
    <artifactId>cajun</artifactId>
    <version>0.7.0</version>
</dependency>
<dependency>
    <groupId>com.cajunsystems</groupId>
    <artifactId>roux</artifactId>
    <version>0.3.0</version>
</dependency>
```

**[JitPack](https://jitpack.io)**

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.CajunSystems</groupId>
    <artifactId>gumbo</artifactId>
    <version>0.7.0</version>
</dependency>
<dependency>
    <groupId>com.github.CajunSystems</groupId>
    <artifactId>bayou</artifactId>
    <version>v0.2.0</version>
</dependency>
```

For everything else, follow the project's README.

---

## 🤝 Get involved

Bug reports, ideas, documentation fixes and pull requests are all welcome. Open an issue in the project it concerns. For Korvai, the most useful thing right now is to write a small program and tell us where the language got in your way.

**Happy coding! 🌶️**
