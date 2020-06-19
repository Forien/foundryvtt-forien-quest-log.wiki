Below is list of all macros made either by me, or by community, that work, interact, or require Quest Log module.

### Open Quest Log
_type: script_
```js
QuestLog.render(true);
```

### Toggle Quest Log
_type: script_
```js
if (QuestLog.rendered)
  QuestLog.close();
else 
  QuestLog.render(true);
```


### Open Quest Details
_type: script_
```js
Quests.open(questId);
```
Alternatively you can simply **_drag&drop quest_** from Quest Log to your Hotbar to automatically create a macro with proper Quest ID