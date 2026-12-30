# Lesson: 14: The Hero’s Trial

Cheat concern: medium

## Estimated time

~60 minutes

## Goal

Write a C# adventure game where the hero’s earlier choice decides which later choice wins.

## Concepts

Nested if / else if / else, remembering an earlier choice in a variable, Trim() and ToLower(), and combining checks with &&.

## Instructions (step by step)

Lesson: The Hero’s Trial. The student writes a C# adventure game where the hero’s earlier choice decides which later choice wins.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Welcome the hero. The student asks for a name, cleans it with Trim() and ToLower(), greets the hero and asks whether they take the trial. Anything but yes shows the goodbye line and the program ends. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Map the story. Before coding more, have the student list the paths: no trial, bad weapon, sword or staff, and then fight or flee for each. Recap nested ifs from assignment 13.
4. Test 1: the weapon. Inside the yes part the student asks for a weapon, cleans the answer, and uses if / else if / else for sword, staff and anything else. An invalid weapon ends the trial, so the dragon must not appear.
5. Test 2: the dragon. The question shows only for a valid weapon. Sword wins with fight, staff wins with flee, any other combination fails. The student may nest this inside each weapon, or check both variables together with &&. Show the lunch example if they want to combine checks.
6. Test every path. Have the student tick off the paths from their list as they run them.
7. Explain it. Ask the student, in their own words, how the program remembers the weapon and uses it to judge the action.

Common mistakes: showing the dragon after an invalid weapon, losing the weapon because one variable is used for two answers, a fail message only for one weapon, braces that close too early, comparing answers that were not cleaned.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Map every path through the story and find the combinations that are easy to forget. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)
- **Resilience**: When a path does the wrong thing, test one small part at a time instead of starting over. (the skill: Persist through difficulty, manage one's emotional responses under pressure, and adjust when circumstances change.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Welcome the hero**
   Student must show: The program greets the hero by the cleaned name and asks about the trial; any answer other than yes shows the goodbye line and nothing more.
3. **Choose a weapon**
   Student must show: Inside the yes part, sword and staff each get their own reply, and anything else ends the trial without the dragon.
4. **Face the dragon**
   Student must show: The dragon question shows only after a valid weapon, and the result depends on both the weapon and the action, with the fail message for every other combination.
5. **Test every path**
   Student must show: The student ran no trial, an invalid weapon, both winning combinations and at least one failing combination, and each ended as the story says.
6. **Explain it**
   Student must show: The student explains in their own words how the program remembers the weapon and uses it to judge the action.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 10

- After checkpoint 1: "Checkpoint 1 of 6 done · about 50 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 40 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 30 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 20 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 10 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Checking two things with && (and)

```csharp
string meal = "soup";
string drink = "tea";
if (meal == "soup" && drink == "tea")
    Console.WriteLine("Lunch deal");
else
    Console.WriteLine("Full price");
```

### A second question only when it makes sense

```csharp
string transport = "bus";
if (transport == "bus")
{
    Console.Write("Which line? ");
    string line = Console.ReadLine();
    Console.WriteLine("Bus " + line);
}
```

### An earlier choice used later

```csharp
string theme = "dark";
Console.WriteLine("Settings saved");
if (theme == "dark")
    Console.WriteLine("Using light text");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
