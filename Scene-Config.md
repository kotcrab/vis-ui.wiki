_This articles applies to VisEditor 0.3_

`SceneConfig` class allows to fully configure systems that are loaded into entity engine. You are even allowed to disable any Vis built-in system. `SceneConfig` is stored inside `SceneParameter` that is passed into `VisAssetManager` when loading scene. See [[Loading Scenes]].

Adding custom system:  
```java
parameter.config.addSystem(new TestSystem());
```
You can also specify system priority: (the higher priority the earlier system will be processed)   
```java
parameter.config.addSystem(new TestSystem2(), Priority.HIGH);
```

Adding custom system by using SystemProvider:
```java
parameter.config.addSystem(new SystemProvider() {
	@Override
	public BaseSystem create (EntityEngineConfiguration config, RuntimeContext context, SceneData data) {
		return new CustomRenderSystem(config.getSystem(RenderBatchingSystem.class));
	}
});
```
`SystemProviders` gives you more control how system is created. For example this is very useful when creating custom render system when you need to obtain instance of `RenderBatchingSystem.class`