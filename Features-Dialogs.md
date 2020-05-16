**Dialogs** are a significant part of the gameplay. The mod makes changes to it that improve user experience. All changes are **turned off by default**. To enable them you need to edit the [[configuration file|Features/Configuration]].

_**KB:** Now only a skill check for a certain value is supported._

## Success chance display for a skill check

`Dialog.DisplayChanceSuccess = 0`

| Val | Behavior                                     |
| - | ---------------------------------------------- |
| **0** | chance [will not](https://i.imgur.com/mHhgaTs.jpg) be indicated               |
| 1 | 🌟 chance will be indicated by [color segments](https://i.imgur.com/RqbkwHU.jpg) |
| 2 | chance will be indicated by [color gradient](https://i.imgur.com/teTadyB.jpg) |
| 3 | chance will be indicated as a [percentage](https://i.imgur.com/IPZ13Lv.jpg)       |
| 4 | [exact requirements](https://i.imgur.com/DmCWwWy.jpg) will be indicated           |

There are two types of checks in the game. Those checks that use a certain probability of success, and those that are tied to a **specific value of the skill**. This option changes only **the last**.

Since the character can either pass the test or not, we have to deceive the player to create uncertainty.

```
Dialog.DisplayChanceAbsoluteInaccuracy = 20
Dialog.DisplayChanceRelativeInaccuracy = 0
```

By default, we create a buffer zone ±20 skill points to the larger and smaller sides of the required skill value.
You can also specify the relative error (in %, but **don’t** put a percent symbol) so that the buffer size depends on the required value, but for large values this will give too much scatter. I don't recommend setting more than 10%.

### Color segments
![](https://i.imgur.com/Xb8sIXh.png)
In **color segment mode**, the buffer zone around the desired value is colored yellow. If the player’s skill is less than the lower border of the yellow zone, the item will be colored red. If more, it will be colored green.

**🌟 I recommend using this mode**, just select the optimal error value. This will not ruin the atmosphere of the game, since any person can evaluate their capabilities in a certain area and will not be engaged in a hopeless business, or vice versa, he will be sure that he will easily solve the problem.

### Color gradient
![](https://i.imgur.com/Ygfyv7c.png)
In the **color gradient** and **percent** modes, a floating window is created. This window shifts randomly in any direction. The maximum value of the offset is equal to half of the inaccuracy.

As in the previous case, the middle of the gradient corresponds to the required value. This can be confusing. So, if passing the test requires 100 skill points, and the character has 100 skill points, and a random number is 0, in the game you will see a chance of passing the test 50%. Of course, you will pass it anyway, no matter what the game says. Therefore, this mode is rather strange.
<br/>As in the previous case, if the value of the character’s skill will significantly exceed the necessary, you will see 100%, and if the value doesn't reach even the lower border of the zone - 0%.