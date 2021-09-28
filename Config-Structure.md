The structure of Creature Interlinkage config is nothing too complicated, it is pretty standard.

***
* **Explaining the structure**
```javascript
{
  "configurations": {
    "left_click": [
    ],
    "right_click": [
      {
        "conditions": [
        ],
        "args": [
        ],
        "target": {}
      }
    ]
  }
}
```

From the top, you have 2 arrays. `left_click` and `right_click`. They are pretty self-explanatory. `left_click` is the things that will happen when player left clicks an entity, `right_click` is the things that will happen when player right clicks an entity.
In side that array, you should have `CILConfigObject`s. They are made up of array: `conditions`, In this `conditions`, array: `args` and lastly target: an `SimpleEntityProvider`. If you don't know what those are. Use the tab that links you to the basics of FCLib config.

Inside `conditions` there should be only conditional arguments. You can put effect arguments in there, but it simply won't do anything.
Inside `args` is where you put all your effect arguments. Eg: E_ItemStack (gives/drops itemstack)

***

* **Example**

Okay now, let's look at an example.

```javascript
{
  "configurations": {
    "left_click": [
    ],
    "right_click": [
      {
        "conditions": [
          {
            "itemRequired": {
              "amount": 1,
              "nbt": "",
              "name": "minecraft:diamond_sword",
              "isTag": false,
              "type": "Item"
            },
            "handType": "DEFAULT",
            "cooldownMatters": true,
            "argumentType": "C_ItemStack"
          }
        ],
        "args": [
          {
            "argumentType": "E_ItemStack",
            "item": {
              "name": "minecraft:iron_ingot",
              "amount": 1,
              "nbt": "",
              "isTag": false
            },
            "chance": 10,
            "dropToGround": true
          },
          {
            "argumentType": "E_Hurt",
            "isPlayer": true,
            "damage": 10,
            "byPassAmour": false,
            "countPlayerKill": false
          }
        ],
        "target": {
          "name": "minecraft:zombie",
          "isTag": false,
          "type": "Entity"
        }
      }
    ]
  }
}
```

Okay, firstly in this example, things are happening when the player right clicks an entity as all the configs are inside the `right_click` array.
Secondly, at the end, the target is "minecraft:zombie". That means this will only happen when the entity that the player is right clicking is a zombie.
Thirdly, there is a conditional argument: `C_ItemStack` inside conditions, meaning this will only occur when the player is holding this given item. In this case, it is "minecraft:diamond_sword". Play around with the other properties, their names are all pretty self-explanatory.
Lastly, in the `args` array, there are 2 effect arguments. `E_ItemStack` and `E_Hurt`. Let's go over them 1 at a time. `E_ItemStack` gives/drops an item to the player, in this case, it is "minecraft:iron_ingot", and "dropToGround" is true, meaning this item will be dropped where the entity is. Also, "chance" is 10, meaning only 10 percent chance that this will happen. So in conclusion, it basically means: have 10% chance to drop iron ingot to the ground when the player right clicks a zombie with an diamond sword.  