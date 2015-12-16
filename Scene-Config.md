_This articles applies to VisEditor 0.3_

`SceneConfig` class allows to fully configure systems that are loaded into entity engine. You are even allowed to disable any Vis built-in system. `SceneConfig` is stored inside `SceneParameter` that is passed into `VisAssetManager` when loading scene. See [[Loading Scenes]].

##### Adding custom system:  
```java
parameter.config.addSystem(new TestSystem());
```
You can also specify system priority: (the higher priority the earlier system will be processed)   
```java
parameter.config.addSystem(new TestSystem2(), Priority.HIGH);
```

##### Adding custom system by using `SystemProvider`:
```java
parameter.config.addSystem(new SystemProvider() {
	@Override
	public BaseSystem create (EntityEngineConfiguration config, RuntimeContext context, SceneData data) {
		return new CustomRenderSystem(config.getSystem(RenderBatchingSystem.class));
	}
});
```
`SystemProviders` gives you more control how system is created. For example this is very useful when creating custom render system and you need to obtain instance of `RenderBatchingSystem`.

##### Disabling built-in systems
```java
parameter.config.disable(SceneFeature.SPRITE_RENDER_SYSTEM);
```
Make sure to read `SceneFeature` Javadoc before disabling system.


##### Enabling built-in systems
```java
parameter.config.enable(SceneFeature.GROUP_ID_MANAGER);
parameter.config.enable(SceneFeature.BOX2D_DEBUG_RENDER_SYSTEM);
```
Some built-in systems are disabled by default, you can enable them in `SceneConfig`.