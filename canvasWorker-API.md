```js
const API = {
	get: {
		skybox:{
			isHidden: undefined//TODO
		},
		galplane:{
			isHidden: undefined//TODO
		},
		sectors: {
			isHidden: undefined//TODO
		},
		scenes: {
			isSceneUsed: undefined, //takes a num as arg, checks if it exists
			allOccupiedScenes: undefined //returns an bool array, each index is the corresponsing scene
		},
		camera: {
			position: undefined,
			rotation: undefined
		}
	},
	set: {
		skybox:{
			init: undefined, //TODO
			hide: undefined,
			show: undefined
		},
		galplane:{
			init: undefined,
			hide: undefined,
			show: undefined
		},
		sectors:{
			init: undefined,
			hide: undefined,
			show: undefined
		},
		scenes:{
			addScene: undefined, 	//Warning. Scene 0 is reserved for Skybox, 
			//Scene 1 for Galplane, Scene 2 for Sectors, Scene 3 for Connection Lines, Scene 4 for System Points
			clearScene: undefined
		},
		camera:{
			position: undefined,
			rotation: undefined,
			update: undefined //when the view changes (resizing for example), the camera's projection matrix needs to be updated.
		}
	}
};
```