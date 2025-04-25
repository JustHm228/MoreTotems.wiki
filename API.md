# Introduction to API

...

# Dependency

...

# Usage

## Interface ``MoreTotemsAPI``

```java
import org.bukkit.Bukkit;
import com.github.justhm228.moretotems.api.MoreTotemsAPI;
```

```java
final MoreTotemsAPI api = (MoreTotemsAPI) Bukkit.getPluginManager().getPlugin("MoreTotems");
```

## ``TotemProcessor``s

### Implementing ``TotemProcessor``

```java
import com.github.justhm228.moretotems.api.event.TotemUsageProcessor;
import org.bukkit.event.entity.EntityResurrectEvent;
import com.github.justhm228.moretotems.api.MoreTotemsAPI;

public class MyTotemProcessor extends TotemUsageProcessor {
    public MyTotemProcessor() {
        super();
    }
    @Override
    public void accept(EntityRessurectEvent e, MoreTotemsAPI api) {
        // Your code here . . .
    }
}
```

### Registration of ``TotemProcessor``s

```java
import com.github.justhm228.moretotems.api.event.TotemProcessors;
```

```java
final MoreTotemsAPI api = ...

final TotemProcessors processors = api.getTotemProcessors();

processors.hookProcessor(new MyTotemProcessor());
```