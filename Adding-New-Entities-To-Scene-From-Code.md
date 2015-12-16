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