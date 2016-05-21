### Examples
First, let me show some examples for you:
```php
woodlogs & !mob:spider # Stop mob spawning on trees except for spiders
dim:TheEnd & chance:0.95 # Greatly reduce the chance of spawning Enderman in "The End" dimension
material:wood & mobtype:monster # Hostile mobs will not spawn in your wooden house anymore
biome: plains # Peaceful plains. Enjoy!
@biometype:SANDY, mob:Ghast, mob:PigZombie, weight:300 # Ghastful desert. Becareful!
```

### Available Tags/Filters in "blacklistRules"
```php
"woodlogs"
"block" ":" modID ":" blockName [ ":" damageValue ]
"position" ":" range "," range "," range
"material" ":" blockMaterialName
"mob" ":" mobName | mobFullName | mobClassName
"mobtype" ":" ("monster" | "animal" | "ambient" | "water")
"dim" ":" (dimensionID | dimensionName)
"chance" ":" probability
"biome" ":" (biomeID | biomeName)
"biometype" ":" biometypeName
```

### Detailed Definition
```php
modID = string
blockName = string
damageValue = range # The damage of ItemBlock, not the block metadata/state.
# That means you can use "minecraft:log:1" to specify any spruce logs,
# but you can not use "minecraft:log:5" to specify horizontal spruce logs
range = "*" | integer | integer "-" integer
blockMaterialName = string
mobName = string # Case insensitive & remove space character
mobFullName = modID "." mobName # The full name of vanilla's mobs are simply their names, no prefix.
mobClassName = string # The name of Java class file. Example: EntityCreeper
mobType = "monster" | "animal" | "ambient" | "water"
dimensionID = integer
dimensionName = string # Case insensitive & remove space character.
# Example: To match "The End" dimension, you can use "TheEnd", "theend" or "tHeENd"
probability = float
biomeID = integer
biomeName = string # Case insensitive & remove space character
biometypeName = string # Case insensitive
```

### Operators
```php
and = "&" | "&&"
or = "|" | "||"
not = "~" | "!"
parentheses = "(" | ")"
```

### Adding/Overriding spawning entries
If the first character of any rule is "@", the rule will be treated as a spawning entry. The format is:

```php
@tag1, tag2, ..., tagN
```

You can use "biome", "biometype", "mob", "weight", "count" tags in spawning entry. The format of "biome", "biometype", "mob" have been explained before, the others are:
```php
weight = integer # The chance of this spawning entry being selected.
# The weights of zombies / skeletons / creepers / spiders in vanilla are both 100
count = range # The size of spawning group. In vanilla it is 4-4
```

### Using whitelist
If the first character of any rule is "-", the rule will be treated as a whitelist.

For example, if you put "-block:minecraft:log:0" after "woodlogs", then mobs can spawn on oak logs.

The rules are applied line by line, if there is conflict between blacklist and whitelist, the latter rule will override the former rule.

### Something you may need
List of biome types

List of vanilla biome ID and names

List of vanilla mob names

List of vanilla dimension ID and names

