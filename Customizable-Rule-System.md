# ⚔️ WH40K EasyCombat DSL System Documentation

## 1. Overview
The **WH40K EasyCombat DSL** (Domain Specific Language) is a lightweight, scriptable engine designed to decouple Warhammer 40,000 combat logic from core Java code. It allows rule designers to define hit rolls, wound calculations, and weapon profiles using a simple, human-readable syntax.

* **Core Engine**: A stack-based Virtual Machine (`RuleVM`).
* **Integration**: Seamless data exchange via `RuleContext` and `VMService`.
* **Reliability**: Precision error tracking with line-numbered `DSLException` reporting.

---

## 2. Architecture & Mechanism
The system operates in a two-stage pipeline:

1.  **Compilation Phase**: The `RuleCompiler` tokenizes the script and generates a sequence of `Instruction` objects (Bytecode).
2.  **Execution Phase**: The `RuleVM` processes these instructions within an `ExecutionContext`. It manages a variable registry and a specialized "Dice Pool" for handling randomized results.



---

## 3. Syntax Guide

### 3.1 Basic Commands
* **Assignment**: `Value -> VariableName` (e.g., `10 -> hp`)
* **Arithmetic**: Supports `+`, `-`, `*`, `/`, `++`, `--`, `+=`, `-=`, `*=`, `/=`.
* **Member Access**: `Object.Property` (e.g., `attacker.S`). 
    * *Note: Supports Map keys or Java Class fields via reflection only.*

### 3.2 Dice & Pool Operations

The DSL uses a **Pool-based** logic. Commands like `roll` and `fixed` create a "Dice Pool" (a collection of integers), while `filter` and `reroll` manipulate those collections.

#### 🗝️ Symbol Legend
| Symbol | Meaning | Example |
| :--- | :--- | :--- |
| `->` | **Flow/Assignment**: Moves result into a variable. | `10 -> hp` |
| `@` | **The Iterator**: Represents each individual die value within a pool. | `@ >= 3` |
| `\|\|` | **Logical OR**: Combines conditions. | `@ == 1 \|\| @ == 2` |
| `&&` | **Logical AND**: Combines conditions. | `@ == 1 && @ == 2` |

#### Instruction Reference
| Instruction | Syntax | Detailed Description |
| :--- | :--- | :--- |
| **roll** | `roll count -> var` | Generates a pool of `count` random integers (1-6). |
| **fixed** | `fixed 1 2 6 -> var` | Manually defines a pool. Essential for testing or "Fate Dice." |
| **reroll** | `reroll p (@ == X) -> p2` | Takes dice matching the condition and replaces them with new rolls. |
| **filter** | `filter p (@ >= X) -> p2` | Creates a new pool containing only the dice that satisfy the condition. |
| **count** | `count pool -> var` | **Converts Pool to Integer**: Counts how many dice are in the pool. |
| **sum** | `sum pool -> var` | **Converts Pool to Integer**: Adds all dice values together. |
| **merge** | `merge pA pB -> pC` | Combines multiple pools into one single large pool. |
| **keep_high** | `keep_high pool N -> p2` | Sort & Select: Takes the N highest values from the pool. |
| **keep_low** | `keep_low pool N -> p2` | Sort & Select: Takes the N highest values from the pool. |
| **print** | `print var` | Debugging tool: Outputs the variable or pool content to the console. |

### 3.3 Advanced Expression Examples

To help you understand the power of the `@` iterator and logical operators:

#### 1. Reroll 1s and 2s
This is a common Warhammer buff (e.g., "Reroll hit rolls of 1 or 2").

```warhammer
roll 10 -> hits
reroll hits (@ == 1 || @ == 2) -> improved_hits
```

### 3.4 Logical Control
* **Conditional (If)**:
    ```warhammer
    if (flag == 1)
        # logic here
    endif
    ```
* **Loop (While)**:
    ```warhammer
    while (hp > 0)
        hp -= 1
    endwhile
    ```

---

## 4. Standard Use Cases

### Case A: Hit Roll (3+)
```warhammer
# Define 5 attacks
5 -> total_attacks
roll total_attacks -> my_dice

# Filter for 3 or higher
filter my_dice (@ >= 3) -> hits
count hits -> hit_count
```

### Case B: Weapon Property Integration
Accessing data passed from the Java application.

```
# 'weapon' is a Map passed via RuleContext
weapon.A -> base_attacks
base_attacks + 1 -> modified_attacks

roll modified_attacks -> p
print p
```

### Case C: Rapid Fire & Weapon Modifiers
This script demonstrates handling situational modifiers (like "Rapid Fire" range) using basic integer arithmetic and conditional logic.
```
# Input: base_attacks (int), is_rapid_fire (int 0 or 1)
base_attacks -> final_a

# If within Rapid Fire range, double the attacks
if (is_rapid_fire == 1)
    final_a * 2 -> final_a
endif

roll final_a -> p
count p -> total_hits
print total_hits
```

### Case D: Feel No Pain (FNP) Save Logic
Simulating a multi-layered saving throw where a unit attempts to ignore incoming damage one by one using a `while` loop.

```
# Input: incoming_damage (int), fnp_threshold (int, e.g., 5)
0 -> wounds_ignored
incoming_damage -> remaining

while (remaining > 0)
    roll 1 -> d
    filter d (@ >= fnp_threshold) -> saved
    count saved -> is_saved
    
    if (is_saved == 1)
        wounds_ignored++
    endif
    
    remaining--
endwhile

incoming_damage - wounds_ignored -> final_damage
```

### Case E: Lethal Hits (Critical Success)
Warhammer 40k often features "Lethal Hits" where a natural 6 skips the Wound Roll and automatically succeeds.

```
# Input: attacks (int), hit_threshold (int)
roll attacks -> dice_pool

# 1. Count Natural 6s (Lethal Hits)
filter dice_pool (@ == 6) -> critical_success
count critical_success -> auto_wounds

# 2. Count regular hits (exclude 6s to avoid double counting)
filter dice_pool (@ >= hit_threshold) -> all_hits
count all_hits -> total_hits
total_hits - auto_wounds -> normal_hits

# Output: normal_hits (to be rolled for wounds) and auto_wounds
print normal_hits
print auto_wounds
```

### Case F: Multi-Unit Buff Calculation
Using data from a "Command Unit" object to buff a "Soldier Unit" via property access.

```
# Input: soldier (Object), commander (Object)
# Logic: Soldiers get +1 Strength if Commander is nearby (is_near=1)

soldier.S -> current_s

if (commander.is_near == 1)
    current_s + 1 -> current_s
endif

# Determine if we wound a Toughness 4 (T4) target
# In WH40K: If S > T, wound on 3+
if (current_s > 4)
    3 -> threshold
else
    4 -> threshold
endif

print threshold
```

## 5. System Constraints

During the current development phase, the following limitations apply:

1. Integer Only: The VM currently only supports Integer mathematics. Floating-point numbers (e.g., 0.5) will result in truncated values or errors.
2. D6 Standard: All roll operations assume a 6-sided die.
3. Single-Level Access: Property access is limited to object.property. Deep nesting (e.g., a.b.c) is not yet supported.
4. Case Sensitivity: Variable names and instruction keywords are case-sensitive.
5. There is no scope, all the variables are sharing the same scope

## 6. Error Handling
The system provides explicit feedback through `RuleResult`. If a script fails, the `getError()` method returns a detailed trace:

`[Runtime Error at Line 4]: Property 'S' not found in Map 'weapon'`

This helps developers and rule writers quickly locate syntax errors or missing context parameters.

## 7. Developer Quick Start

```Java
// 1. Prepare Context
RuleContext ctx = new RuleContext();
ctx.set("attacks", 10);

// 2. Load and Execute
VMService.loadRule("MyCombat", "roll attacks -> p \n count p -> result");
RuleResult res = VMService.run("MyCombat", ctx);

// 3. Process Result
if (res.isSuccess()) {
    System.out.println("Result: " + res.getValue("result"));
} else {
    System.err.println("Error: " + res.getError());
}
```