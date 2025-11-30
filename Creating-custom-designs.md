### Before you begin

You need to know HTML and CSS in order to make your own `chat message` / `alert` / `osu! embed` design

# Setup

1. Open the StreamElements editor
2. Open the `Fields` tab
3. Find the field responsible for switching the style of the element you want to edit
 - Those would be `msgStyle`, `alertStyle`, or `embedStyle`
4. Inside of the `options` object, add a new unique entry with the value and label for your custom design

Finished edit should look more or less like this:
```json
"embedStyle": {
    "group": "osu! integration",
    "type": "dropdown",
    "label": "Embed style:",
    "value": "osu-embed-a",
    "options": {
      "osu-embed-a": "Type A (osu!web)",
      "osu-embed-b": "Type B",
      "osu-embed-c": "Type C",
      "my-custom-embed": "Custom embed"
    }
  },
```

Remember the value you put in there for later. In this case it would be `my-custom-embed`.

# HTML

Inside of the HTML tab, you will find a templates tag like this:
```html
<templates class="hide">
    <!-- A lot of stuff will be here -->
</templates>
```

Create a new tag with the value you put in the fields JSON
```html
<templates class="hide">
    <my-custom-design>
    </my-custom-design>
    <!-- A lot of stuff will be here -->
</templates>
```
Anything you put in-between those tags will render each time the appropriate event comes.

Add your own HTML and CSS as you see fit. Make sure to give your elements unique class names, so they don't overlap with ones already used by the widget (unless you want to reuse them, in which case it's fine)

It's important that you put this div as the direct child of your template. Without it, things like deleting messages and message animations will not work. You also shouldn't put any other direct children besides the one mentioned earlier inside your template. If you did, they would not be deleted properly when messages flow in.

# Variables

To populate your template with the event data, you're gonna need to add JS template strings to your HTML template.

Here's a breakdown of what each one does:

### Message

- `uId` - ID of the user
- `msgId` - ID of the message
- `badges` - All badges
- `badgeStyle` - A class to dictate whether badges are visible or not. Empty string if they are, `hide` if they're not.
- `replyTo` - Username of the user being replied to
- `replyBody` - The message the user is replying to
- `replyIcon` - Arrow icon
- `replyStyle` - A class to dictate whether the reply is visible or not. Empty string if it is, `hide` if it's not
- `pronoun` - The user's pronoun. `null` if unset
- `pronounStyle` - A class to dictate whether the pronoun is visible or not. Empty string if it is, `hide` if it's not
- `totalMessages` - The `#` of the message since the widget was loaded
- `userRole` - Role of the user. Either `regular`, `subscriber`, `vip`, `moderator`, or `broadcaster`
- `roleIcon` - The icon associated with the user's role. Set in fields.
- `roleIconStyle` - A class to dictate whether the role icon is visible or not. Empty string if it is, `hide` if it's not
- `animationIn` - The "in" animation set in fields
- `avatar` - The sender's avatar
- `username` - The sender's username
- `color` - The sender's username color. Sourced from `usernameColorSource` in fields
- `emoteOnly` - A css class. `emote-only` if the message contains only emotes, an empty string otherwise.
- `message` - The message content, including emotes rendered as `<img />` tags.