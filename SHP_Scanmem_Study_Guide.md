# SHP: Scanmem Study Guide

This guide summarizes **scanmem**, a command-line memory scanning tool. It covers the workflow for locating and modifying values in a running process.

## 1. What is scanmem?

**Scanmem** is a utility that searches process memory for values and allows modification of those values while the program is running. It provides similar functionality to Cheat Engine but as a lightweight command-line tool.

Use scanmem when you need to:
- Find where a specific value is stored in memory.
- Narrow down candidates by filtering across multiple searches.
- Modify runtime values to change program behavior.

## 2. Installation and startup

Install scanmem on Linux:

```bash
sudo apt-get install scanmem -y
```

Start a target program and identify its process ID:

```bash
pgrep <program_name>
```

Attach scanmem to the running process:

```bash
scanmem <pid>
scanmem $(pgrep supertux)  # Combined form
```

Scanmem enters an interactive prompt where you type commands.

## 3. Core commands

### Search for a value

Type the value you're looking for and press Enter. Scanmem searches all readable memory in the target process and reports how many locations contain that value (matches).

```
> 100
Found N matches
```

Each subsequent search **narrows the existing match list** by looking only in previously found locations. This progressive filtering is the key to converging on the actual variable.

**Workflow:**
1. Start the program and initialize it to a known state.
2. Search for the initial value (e.g., the number of coins = 5).
3. Perform an action that changes the value in the program (e.g., collect a coin, now 6 coins).
4. Search for the new value (6).
5. Repeat until the match list is small enough to pinpoint the variable.

### List all current matches

```
> list
```

Displays all addresses and their current values that match your search criteria. When the list is short (a few addresses), examine it closely to identify the actual variable.

### Modify values at matched addresses

```
> set <new_value>
```

Replaces the value at all currently matched addresses with `<new_value>`. For example:

```
> set 999
```

This writes `999` to all candidate memory locations. You then verify in the program whether the change took effect.

### Update the display

```
> update
```

Refreshes the match list to reflect changes made by `set`. After a `set` command, run `update` and then `list` to confirm which addresses now contain the new value.

**Recommended sequence:**
1. `set <value>`
2. `update`
3. `list`

### Reset the search

```
> reset
```

Clears the match list and starts over if you make a mistake or want to search for a different value.

### View help

```
> help
```

Displays all available commands and their descriptions.

## 4. A typical scanmem workflow

**Goal:** Find and modify the coin counter in a game.

1. **Start the program and get the PID:**
   ```bash
   ./game &
   scanmem $(pgrep game)
   ```

2. **Initial search** — the game shows 0 coins:
   ```
   > 0
   Found 1234567 matches
   ```

3. **Collect one coin** in the game (now displays 1 coin):
   ```
   > 1
   Found 10 matches
   ```

4. **Collect another coin** (now displays 2 coins):
   ```
   > 2
   Found 2 matches
   ```

5. **List to see the candidates:**
   ```
   > list
   [ 0] 0x7fff1234, 2
   [ 1] 0x7fff5678, 2
   ```

6. **Modify one address to test:**
   ```
   > set 999
   > update
   > list
   ```

7. **Check the game** to see if the coin counter changed. If yes, you've found the right address.

8. **Modify again to confirm:**
   ```
   > set 50
   > update
   ```

## 5. Key principles

- **Progressive narrowing:** each new search filters the previous list, so search logically and systematically.
- **State changes:** values change in the program as you interact with it. Reflect this in scanmem by searching for the new value.
- **Multiple candidates:** memory may contain the same value in many places. Narrow by searches or by modifying and observing which address affects behavior.
- **Persistence:** once you've found and modified an address, further changes via `set` take effect immediately in the running process.

## 6. Exam relevance

Scanmem demonstrates:
- Understanding of process memory layout and runtime state.
- Ability to locate critical program state dynamically.
- Practical tampering technique without code modification.

**Exam scenario:** You may be given a running binary and asked to find and modify a specific value (score, flag, counter, etc.) using scanmem.

## 7. Common pitfalls

- **Too many matches:** your initial search was too broad. Perform an action that changes the value and search for the new value to narrow down.
- **Forgetting to `update`:** after a `set` command, the display does not refresh automatically; you must run `update` to see the new state.
- **Multiple identical values:** if the program stores the same value in multiple places (e.g., display and internal state), use `set` on one at a time and check which one affects behavior.
- **Value encoding:** if the displayed value does not match your search (e.g., the program shows "100 coins" but stores it as 0x64 in hex), you may need to convert or search differently.

## Review checklist

- [ ] I can find the PID of a running process.
- [ ] I can start scanmem and attach to a process.
- [ ] I can search for a value and understand how successive searches narrow the match list.
- [ ] I can list matches and interpret the addresses and values.
- [ ] I can use `set` to modify values and `update` to refresh the display.
- [ ] I can confirm that a modified value actually affects the program's behavior.
- [ ] I understand why progressive searching (search → act → search) converges on the target variable.
