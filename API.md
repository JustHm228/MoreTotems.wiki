# API

## Dependency

...

## Interface ``MoreTotemsAPI``

```java
import org.bukkit.Bukkit;
import com.github.justhm228.moretotems.api.MoreTotemsAPI;
```

```java
final MoreTotemsAPI api = (MoreTotemsAPI) Bukkit.getPluginManager().getPlugin("MoreTotems");
```

## ``TotemProcessor``s

```java
import com.github.justhm228.moretotems.api.event.TotemProcessors;
```

### Implementing ``TotemProcessor``

```java
import org.bukkit.event.entity.EntityResurrectEvent;

public class MyTotemProcessor extends AbstractTotemProcessor<EntityRessurectEvent> {
}
```

### Registration of ``TotemProcessor``s

```java
final MoreTotemsAPI api = ...

final TotemProcessors processors = api.getTotemProcessors();
```