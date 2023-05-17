# Finality
* KubeJS refuses to hide the watering cans from Pickle Tweaks and I tried making it ignore NBT, but it still does not work.
```js
onEvent('jei.hide.items', event => {
	// Hide items in JEI here
	// event.hide('minecraft:cobblestone')
	event.hide('pickletweaks:watering_can')
	event.hide('pickletweaks:reinforced_watering_can')
})
```

***

# Finality Tau