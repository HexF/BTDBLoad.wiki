# BTDBMod Format

The BTDBMod format at this time only supports modifying values in the JSON config files and not adding any extra assets.

## How it is formatted

```json
{
    "title":"Demo Mod",
    "author":"BTDBLoad Contributors",
    "pool":false,
    "patches":[
        {
            "file":"TowerDefinitions/SuperMonkey.tower",
            "patch":{
                "BaseCost":0,
                "Upgrades[0][1]":"Plazma Blazzt"
            }
        }
    ]
}
```

### Title

The name to be displayed under the name of the mod

Type: `string`

### Author 

The author of the mod

Type: `string`

### Pool

Is it possible the user will get pooled for using this mod?

Type: `boolean`

### Patches

An array of patches to deploy

Type: `array of btd.patch`

#### btd.patch

A patch for files.

Type: `object`

##### File

The file to patch, relative to the `Assets/JSON` directory

Type: `string`

##### Patch

An object with patches to deploy on the file.

The keys of this object will be a [JSONPath](https://jsonpath.com/) that points to what value to update. It is possible to update multiple options at once with 1 JSONPath

Type: `object`


