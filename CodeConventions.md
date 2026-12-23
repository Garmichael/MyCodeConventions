# Naming

- Names should indicate exactly what they are.

- No puns/jokes, unpronounceable names, abbreviations, or single letter variable names (except things like x, y).
	Examples of bad names: murder (instead of kill), Looper (instead of iterator), timeHr, e, o, mngr, etc.

- Don't encode the variable type into the name.
	Examples of bad names: ageInt, usernameString, etc.

- Name collections with the plural of what they hold: `enemies`, not `enemyList` or `enemyArray`.

- In large for-loops, call the index what it is. enemyIndex, floorIndex, etc. For short loops, i or index is fine.

- Name booleans as yes/no questions, starting with `is`, `has`, `can`, or similar: `isGrounded`, `hasShield`, `canDoubleJump`.

## Capitalization

Follow standard C# capitalization:

| What | Style | Example |
| --- | --- | --- |
| Namespaces, classes, structs, records, enums, enum values | PascalCase | `BlockSpawner`, `JumpState.Airborne` |
| Interfaces | PascalCase with an `I` prefix | `IDamageable` |
| Methods, properties, events | PascalCase | `SpawnBlock()`, `JumpHeight` |
| Constants | PascalCase | `MaxJumpCount` |
| Private fields | _camelCase | `_spriteBatch` |
| Local variables, parameters | camelCase | `jumpsRemaining` |
| Files, folders | PascalCase, named after what they contain | `BlockSpawner.cs`, `MagicSpells/` |


# Files and Folders

- Keep each module or feature in its own folder, and each component of that module or feature in its own file. It should be easy to find code just by navigating the directory structure by name.

- One class, struct, enum, or interface per file. The file is named after the type it holds: `BlockSpawner` lives in `BlockSpawner.cs`.

- Namespaces mirror the folder structure: `Source/MagicSpells/Fireball.cs` is in `namespace BlockJumper.MagicSpells;`.

- Use file-scoped namespaces (`namespace BlockJumper.MagicSpells;`), not a braced namespace block.

- File and folder names follow the same naming rules as variables and functions.

## Member Order

- Fields and properties go at the top of the class, followed by constructors.

- Methods go in execution order, regardless of whether they are public or private. If `MethodB` is only called by `MethodA`, `MethodB` comes right after `MethodA`. A class should read top to bottom in the order its code runs.

- A method called from several places goes after the first method that calls it.


# Formatting

- Opening braces go at the end of the line that starts the block, never on a line by themselves (K&R style). `else` goes on the same line as the closing brace before it.

- Put a space before an opening brace unless it is the first character on the line. Don't put a space between a keyword and its parenthesis: `if(isGrounded) {`, not `if (isGrounded){`.

```
public class BlockSpawner {
    private readonly List<Block> _blocks = new();

    public void SpawnBlock(Vector2 position) {
        if(_isSpawningPaused) {
            return;
        }

        _blocks.Add(new Block(position));
    }
}
```

- Always use ```{}```'s with if, for, foreach, while, and other scoped blocks, even if the content is just one line.

- Do not use single-line code for scoped blocks. For example, avoid: `if(hasGun) { return ammoCount; }`. Put the `return` statement on its own line.

- Scoped blocks should always have a blank line below them, and a blank line above them unless it is the first line of code inside a scoped block. Leave out the blank line below a block when the next line is a closing brace.

- Do not use multiple consecutive blank lines.

- For method declarations with many arguments, put each argument on its own line:

```
public void RenderImage(
    Rectangle source,
    Rectangle destination,
    Vector2 scale,
    float rotation,
    int depth
) {
    _spriteBatch.Draw(...);
}
```


# Functions

- Functions should be as small as you can make them. In game dev, this can be difficult given the number of properties and mathematical operations needed for simple tasks, but the goal is smaller functions. The following rules will assist in this.

- Functions should do one single thing only. A function either answers a question or changes something, never both, and its name says which. A function that finds an item in a collection should do only that: it shouldn't modify any state, instantiate anything, or otherwise affect the application. A function that changes state, like `DamageEnemy(enemy, amount)`, should have a name that makes that change clear.

- Don't Repeat Yourself (keep it DRY). Any functionality that is repeated anywhere in the codebase should be extracted to its own method and stored in an appropriate class. Code that doesn't repeat exactly but repeats a lot should have those differences handled through arguments to the extracted method.

- Extract out lengthy code that does one specific necessary thing for the function. For example, suppose you have a method called CleanFridge. This method works by first removing all the objects in the fridge, then wiping down the shelves, then discarding expired food, then replacing the objects inside the fridge. This is one method with one single responsibility, following that rule, but made up of multiple steps. This method should look like:

```
public void CleanFridge(Fridge fridge) {
    RemoveFridgeObjects(fridge);
    WipeShelves(fridge);
    DiscardExpiredFood(fridge);
    ReplaceFridgeObjects(fridge);
}
```

- Only pass in arguments and values that are needed for that method. If a method is checking the floor level, only pass in `floor.Level`, not the whole floor object.


# Control Flow

- Avoid nesting as much as possible. Nesting can be difficult to avoid when iterating through multiple things, but it must be reduced. Some techniques to avoid nesting include:
	- Guards. Instead of putting things inside an if-statement, check for the negative condition and return from the method early, leaving the remaining code to operate outside of a scoped block.

	- Combine conditions. Instead of nesting two if-statements, combine them into one condition.

```
Before:

    if(isValidName) {
        if(isNameUnused) {
            EnterNameIntoDatabase(name);
        }
    }

After:

    if(!isValidName || !isNameUnused) {
        return;
    }

    EnterNameIntoDatabase(name);
```

- Whenever possible, use `foreach` instead of `for(int index ...`. This reduces the number of variables used and the statement reads more like English.

- Avoid lengthy if-else chunks. In cases where you would normally use a lengthy if-else, instead create a dictionary where the conditions are represented in the key and the outcome in the value, then either iterate through the dictionary or select the appropriate key.

- Only use switch statements on enums. For anything else, avoid them in the same manner as lengthy if-else chunks; they are prone to bugs.

- Avoid using the `continue` keyword to skip iterations in a loop. Instead, nest the logic inside an if. Continue often causes difficult-to-track bugs.

- Cache complex conditionals as booleans and use the boolean in the if-statement's conditional.

```
Before:

if(isAirborne && jumpsRemaining > 0 && !isStunned) {
    Jump();
}

After:

bool canDoubleJump = isAirborne && jumpsRemaining > 0 && !isStunned;

if(canDoubleJump) {
    Jump();
}
```

- For conditionals that are long or use three or more conditions, put each condition on its own line. This makes each condition easy to read at a glance.

```
bool canDoubleJump = isAirborne &&
                     jumpsRemaining > 0 &&
                     !isStunned;
```


# Configuration

- Make as much as possible configurable. Gameplay values, tuning numbers, debug switches, and anything else we might want to tweak belong in a config, not hard-coded into logic.

- Each area of the game gets its own config: `DebugConfig`, a core `GameConfig`, `MagicSpellsConfig`, and so on.

- Configs are saved in the project so they are versioned along with the code.

- Avoid magic numbers in logic. If a number tunes how the game behaves, it comes from a config.

# Miscellaneous Conventions

- Don't use the `var` keyword. Use explicit types. Target-typed `new()` is allowed, since the type is still written out: `List<Block> blocks = new();`

- Always explicitly include the `private` keyword for private class variables and methods.


# Comments

- Do not use comments. This is controversial to programmer dogma, but the simple fact is that good code does not need comments in the same way that a well written story does not need footnotes. Code should be readable by its names and structure. If you find yourself needing a comment, rewrite the code so that it doesn't need it.

- If a section of a method requires a comment to explain what it does, extract that chunk of code into its own method and name it in a way that a comment isn't needed to explain what it does.

- Do not leave commented-out code in the repository. Instead of commenting out code, simply delete it. If that code needs to be retrieved, it's stored in the commit log.

## Allowable Comments:

- //Todo: task
	- Todo comments can be searched and there are IDE tools that will display all the todo comments. We can't always address some code during our current task, and often it is best to write a note to ourselves to return to this and carry on with our current task. After our current tasks are finished, it should be a priority to find and address all of these todo comments that we left.

- Comments that explain why something is done. These should still be avoided since they tend to imply some hack or workaround was implemented. Hacks and workarounds should be avoided and the code should be done correctly the first time. Occasionally, this will be unavoidable, in which case a comment explaining why this workaround is necessary is helpful.

- ///\<summary\>. These comments should also be rare and only used in the case of explaining how or why to use said method. If we were writing open source code that requires automatic documentation, these should be common. We're not though. If a summary is needed, it often means that the method name is not descriptive of what its responsibility is and should be renamed.
