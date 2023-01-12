This page of the wiki will show you how to make a custom ability. Custom abilities are made using KubeJS scripts. 

1. Make a file in the addon scripts directory.
2. Add the code to register the ability.
```js
StartupEvents.registry('palladium:abilities', (event) => {
    // ID of the condition will be: 'kubejs:mycoolpack/mycoolability'
	event.create('mycoolpack/mycoolability')
});
```
3. Add a preset icon.
```js
StartupEvents.registry('palladium:abilities', (event) => {
	event.create('mycoolpack/mycoolability')
		.icon(palladium.createItemIcon('palladium:vibranium_circuit'))
});
```
4. Add the first tick handler.
```js
StartupEvents.registry('palladium:abilities', (event) => {
	event.create('mycoolpack/mycoolability')
		.icon(palladium.createItemIcon('palladium:vibranium_circuit'))
		
		.firstTick((entity, entry, holder, enabled) => {
			entity.tell('First Tick!');
		});
});
```
5. Add the tick handler.
```js
StartupEvents.registry('palladium:abilities', (event) => {
	event.create('mycoolpack/mycoolability')
		.icon(palladium.createItemIcon('palladium:vibranium_circuit'))
		
		.firstTick((entity, entry, holder, enabled) => {
			entity.tell('First Tick!');
		});

		.tick((entity, entry, holder, enabled) => {
			if (enabled) {
				entity.tell('Tick!');
			}
		});
});
```
6. Add the last tick handler.
```js
StartupEvents.registry('palladium:abilities', (event) => {
	event.create('mycoolpack/mycoolability')
		.icon(palladium.createItemIcon('palladium:vibranium_circuit'))
		
		.firstTick((entity, entry, holder, enabled) => {
			entity.tell('First Tick!');
		});

		.tick((entity, entry, holder, enabled) => {
			if (enabled) {
				entity.tell('Tick!');
			}
		});

		.lastTick((entity, entry, holder, enabled) => {
			entity.tell('Last Tick!');
		});
});
```
