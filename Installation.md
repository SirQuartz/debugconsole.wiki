1. Place the addons/Debug Console folder in your project's root directory.
2. Open your Godot project and go to Project> Project Settings> Autoload.
3. Click the folder icon next to "Path" and navigate to the debug console folder
4. Add the `console.tscn` scene as a singleton and enable it. Ensure that it's at the top of your load order.
5. Create a new input action by going to Project > Project Settings > Input map. Then add a new action called "debug" and assign it a key.