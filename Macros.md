Below is list of all macros made either by me, or by community, that work, interact, or require Quest Log module.

### Open Quest Log
_type: script_
```js
game.questlog.render(true);
```

### Toggle Quest Log
_type: script_
```js
if (game.questlog.rendered)
  game.questlog.close();
else 
  game.questlog.render(true);
```


### Open Quest Details
_type: script_
```js
game.quests.open(questId);
```
Alternatively you can simply **_drag&drop quest_** from Quest Log to your Hotbar to automatically create a macro with proper Quest ID