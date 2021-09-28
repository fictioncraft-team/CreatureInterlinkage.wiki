The structure of Creature Interlinkage config is nothing too complicated, it is pretty standard.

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

Inside `conditions` there should be only conditional arguments.