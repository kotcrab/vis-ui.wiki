Runtime has two built-in managers that allows to get entities and group by their ID set in VisEditor.

* VisIDManager - allows to get entities by string id
* VisGroupManager - allows to get entities by string id and int id

### Examples

#### VisIDManager
```java
public class TestManager extends Manager implements AfterSceneInit {
	//this will be automatically assigned by artemis-odb
	private VisIDManager idManager;

	@Override
	public void afterSceneInit () {
		//if there is only one entity with this id
		Entity player = idManager.get("player");

		//if there are multiple entities with same id
		Array<Entity> entites = idManager.getMultiple("enemies");
	}
}
```

#### VisGroupManager
```java
public class GroupManagerTest extends Manager implements AfterSceneInit {
	//this will be automatically assigned by artemis-odb
	private VisGroupManager groupManager;

	@Override
	public void afterSceneInit () {
		//get group by string id
		Array<Entity> group = groupManager.get("group");

		//get group by int id (not recommend)
		Array<Entity> anotherGroup = groupManager.get(0);
	}
}
```
`VisGroupManager` can be disabled in [[Runtime Configuration]]