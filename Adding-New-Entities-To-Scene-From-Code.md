Each entity that is rendered on screen have at least 3 components:
* Renderable - stores Z index
* Layer - stores layer ID
* Component holding content to render: eg. VisSprite, VisText, VisParticle etc.

```java
world.createEntity().edit()
	.add(new Renderable(0)) //z index
	.add(new Layer(0)) //layer id
	.add(new VisSprite(textureRegion))
	.add(new Transform(), new Tint(), new Origin())
```

### Using Layers ID properly
Changing layers order in VisEditor causes layer ID to change. If you are using multiple layers you shouldn't use constant int numbers but instead retrieve int id during runtime using layer name. For example:
```
int layerId = scene.getLayerDataByName("background").id;
```

### EntityComposer
_(available since VisRuntime 0.3.3)_

Entity composers greatly simplifies creation of VisRuntime type entities, you no longer need to remember what component types are required for certain type of entity.

Examples:
```java
// Create EntityComposer
EntityComposer composer = new EntityComposer(scene);

// Optionally set default z index and layer
composer.setDefaultLayerId(0);
composer.setDefaultZIndex(0);

// Create new sprite entity
entityComposer.sprite(textureRegion, positionX, positionY).finish();
// Or from another VisSprite instance
entityComposer.sprite(visSprite, positionX, positionY).finish();
```

You can also perform further customization of created entity:
```java
SpriteEntityComposer spriteComposer = composer.sprite(textureCache.getRegion(asset), 0, 0);
spriteComposer.getTint().set(1f, 0f, 0f, 1f);
spriteComposer.finish();
```
You must call `finish()` after you are done to allow creating next entities.