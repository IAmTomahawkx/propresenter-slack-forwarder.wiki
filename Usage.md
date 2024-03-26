## Usage (slack)

Once set up (see [[Setup and troubleshooting]]), the bot will automatically read messages from the designated Slack channel.

### Scanning
The app will scan for 4-digit numbers in all messages sent to the designated channel (max 1 per message), and will send them to the auditorium. Any message that starts with `!` will be ignored (No numbers or keywords will trigger).
When a number is found, the app will respond with one of the following reactions:
- 📲 : The number has been sent to the auditorium
- ❌ : The number is blacklisted, and has been discarded
- ⌛ : The number has been put in the [queue](#Queue)
- 👍 : The number has been displayed and is now removed

![image](https://github.com/IAmTomahawkx/propresenter-slack-forwarder/assets/47765953/4420681e-86f8-45fa-8944-707579f0463a)


### Queue
When number(s) are already being displayed and more are received, the app will put those numbers into the queue. It will inform the Slack channel of this using a ⌛ reaction. They will be displayed once the previous numbers in the queue have been displayed.

![image](https://github.com/IAmTomahawkx/propresenter-slack-forwarder/assets/47765953/3acf3bc4-669b-474a-a534-eff2979d4234)


### Displaying
Once a number has reached the front of the queue, it will be displayed (potentially in a batch of multiple numbers) on screen. The messages containing each number will receive a 📲 reaction.
Once the numbers have been removed from the screen, the app will add a 👍 reaction to each of the messages.

### Keywords
There are a couple keywords available for managing the app from Slack. These will be triggered if they are found **anywhere** within a message. Be sure to add `!` to the start of the message if this isn't desired.
- cancel : cancels the *current* number, removing it from screen and displaying the next one. (TODO: this should probably remove the last number added to the queue)
- repeat : this repeats the last number in the queue. It will be added to the queue if it cannot be put directly up.
