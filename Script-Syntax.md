Welcome to the CStory wiki!

# Scenario

A scenario is a part of a story. It includes what happens now and what happens next.
A typical structure of a scenario will be:
```
:: old_poem
“就在圣诞前夜，就在整艘飞船里。
我们被尖锐的雷达警报声惊醒？”
[[没这样的诗吧。|not_poem]] | [[唔……是谁？|whos_this]]
```

## Declaration
The ``:: old_poem`` is the declaration of a scenario: ``::`` followed by a whitespace and the id of the scenario. The id shall not have any whitespace.

## Script (conversation)
After the declaration, the plain text will be pumped to the player line by line.

### Others' words
```
<aries>阿里思：泰勒！你要晃荡去哪里啊？</aries>
<doc>医生：泰勒！你本来准备去干嘛？</doc>
```
These will indicate that these words are spoken by other characters instead of the main character. On different clients, it may have different implementations.

## Player's Decisions
```
[[没这样的诗吧。|not_poem]] | [[唔……是谁？|whos_this]]
```

This is a declaration of the decision (options) for player to choose. ```[[``` and ```]]``` mark a decision (option). Then, the first part is the text to be displayed to the player, and the later part ```not_poem``` indicates the next scenario to go to.

```|``` between the decisions will separate the decisions for the sake of readability.

If no text is defined, an option should at least includes the next scenario id. For example, ```[[why_me]]``` will directly jumps to ```why_me```. 

### Random state

Using ```either()``` can introduce randomness to the game. For instance, the story will randomly go to any of these scenarios:

```
[[either("shepherd_talk","key_talk","aries_talk","bos_talk","artesa_talk")]]
```

### Decision Text
The text can be split into multiple messages by ```^```. For instance, ```[[也许等你回地球就好了。^等你一站在地球的土地上，也许你就又会有安全感了。|safe_earth]]```

### Delay

You can delay the response for 5 minutes by using ```delay 5m``` as the text. Separated by ```^```, the latter part is the message to be sent to the player immediately.

```[[delay 1m^泰勒在保持沉默|silent_over]]```

After this delay, the story will go to ```silent_over```.

Available time units are:
* hour: ```h```
* minute: ```m```
* second: ```s```

## Reserved variable/scenario names

The following scenario names are reserved for internal use.

* ``:: Start`` is the starting point of any script.
* ``:: StoryTitle`` is the title of the script.
* ``:: StoryAuthor`` is the author of the script.
* ``gameover`` is marks the end of the game.

# Variables

Variables can save statuses of a game play.
It can be declared, accessed and modified inside a scenario.

```
<<set $cockpit_no_mission_visited = false>>
```

When declared, it should always be initialized with a value. Both modifying and declaring share the same command ```set```.

## Types of variable

* String: ```"here is a string"```
* Integer: ```42```
* Boolean: ```true``` and ```false```
* Null: ```null```

# Flow Control (Logic)

Logic and flow control let the script to be much more intriguing to players.

The basic flow control is:
```
<<if $alienmention is false>>[[什么？你是说非法移民吗？|illegal_aliens]] | [[你指的是真的外！星！人！吗？|actual_aliens]]
<<elseif $alienmention is true>>[[哦，对，你说过了。|mentioned_aliens]] | [[你指的是真的外！星！人！吗？|actual_aliens]]
<<endif>>
```

```<<if $alienmention is false>>``` starts the flow, where ```$``` indicates the name of the variable, and ```is false``` is the condition to be evaluated.

Other operands includes:
* Comparison: ```>``` and ```<```

The statements (commands or plain script) follows right after.

```elseif``` and ```else``` is optional.

```endif``` ends a flow.