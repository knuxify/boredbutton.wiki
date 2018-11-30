The ``bored`` utility uses idea lists to display ideas.

![An example idea](https://awo.oooooooooooooo.ooo/i/axi8.png)

The idea list is stored in a file called _**homedir**/.bored/idealist.txt_ (where **homedir** is your home directory).

Each idea is formatted like this:
![Example idea in the idea file](https://awo.oooooooooooooo.ooo/i/q2sl.png)

Let's go over each line.
- **ID_XX_** - The idea's ID. More on that in a bit.
- **name="foo"** - The idea header.
- **desc="bar"** - The idea description.

**_Note: The name and desc are loaded as full variables._**

The ID is very important, as it's how the program picks the idea to display. Here's how the ID picking process goes:
1. The program runs a grep command to get the total ID count.
2. The ID is randomly picked, from 1 to the ID count.
3. The program runs another grep command, this time searching for the chosen ID.
4. The ID and the 2 next lines (which totals to the ID, the header and the description) are saved to a temporary file.
5. The temporary file is executed (with all the output being sent to the void:tm:)
6. The header and description are printed out, alongside with the "So you're bored" lines.

Due to how this process works, the order of the IDs is not important, but there mustn't be any skipped IDs.