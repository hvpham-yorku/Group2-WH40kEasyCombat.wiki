# ⚔️ WH40K EasyCombat DSL / VM Rule System Documentation

## 1. Overview
The **WH40K EasyCombat DSL / VM Rule System** is a lightweight rule-execution engine used to move combat modifiers and custom rule logic out of hardcoded Java branches and into editable scripts.

In the current project, this system is mainly used for:

- loading built-in `.rule` scripts from `src/main/resources/dsl/`
- compiling and executing custom rules through the **VM engine**
- powering the **Rule Editor**
- applying dynamic modifiers during **auto-battle**, **shooting**, and **fight-phase** resolution

Key runtime components include:

- **Compiler**: `RuleCompiler`
- **Virtual Machine**: `RuleVM`
- **Rule Service Layer**: `DefaultRuleService` and `VMService`
- **Execution Context**: `RuleContext` and `ExecutionContext`
- **Rule Editor Integration**: `RuleEditorService`, `VisualVmScriptBuilder`, and `EditorRuleApplicationService`

This design allows the project to support customizable combat effects without modifying core combat services every time a new rule is added.

---

## 2. Architecture & Mechanism

The system operates in two stages:

1. **Compilation Phase**  
   `RuleCompiler` reads DSL source code and converts it into a list of `Instruction` objects.

2. **Execution Phase**  
   `RuleVM` executes those instructions inside an `ExecutionContext`, reading and writing variables from `RuleContext`.

### Core Flow
```text
.rule file / editor-generated script
                ↓
          RuleCompiler
                ↓
         CompiledRule
                ↓
      DefaultRuleService / VMService
                ↓
             RuleVM
                ↓
        ExecutionContext
                ↓
  RuleResult + updated context variables
```

### Project Integration
In the current project, the DSL system is connected to:

- `Main.java`  
  Loads built-in DSL rule files at startup through `VMService.loadFolder(...)`

- `RuleEditorService`  
  Stores and manages editor-created rules

- `VisualVmScriptBuilder`  
  Generates DSL scripts from visual rule-editor settings

- `EditorRuleApplicationService`  
  Builds the VM context, executes matching rules, and reads modifier outputs back into combat logic

---

## 3. Syntax Guide

### 3.1 Basic Assignment

The DSL uses **flow-style assignment**:

```warhammer
10 -> hp
attacks + 1 -> final_attacks
```

This means:

- evaluate the left side
- store the result into the variable on the right side

---

### 3.2 Supported Expressions

The current parser supports:

- integers
- booleans: `true`, `false`
- quoted strings: `"text"` or `'text'`
- arithmetic: `+`, `-`, `*`, `/`
- comparison: `==`, `>`, `>=`, `<`, `<=`
- logical operators: `&&`, `||`, `!`
- unary negative: `-value`
- parentheses: `( ... )`
- single-level property access: `object.property`

Examples:

```warhammer
weapon_bearer_count + 1 -> attacks_modifier
attacker.alive_models > 5 -> large_unit
weapon.strength_value >= 8 -> high_strength
```

---

### 3.3 Pool-Based Dice Operations

The DSL uses a **DicePool** model.

Operations such as `roll`, `filter`, `reroll`, `keep_high`, and `merge` work on pools of integers rather than on a single scalar value.

#### Symbol Guide
| Symbol | Meaning | Example |
| :--- | :--- | :--- |
| `->` | store result into a variable | `10 -> hp` |
| `@` | current die value when iterating a pool | `@ >= 4` |
| `||` | logical OR | `@ == 1 || @ == 2` |
| `&&` | logical AND | `@ >= 4 && @ <= 6` |

#### Instruction Reference
| Instruction | Syntax | Description |
| :--- | :--- | :--- |
| `roll` | `roll count -> var` | Rolls `count` D6 and stores the resulting `DicePool`. |
| `fixed` | `fixed 1 2 6 -> var` | Creates a pool with manually specified dice values. |
| `filter` | `filter pool (@ >= X) -> p2` | Creates a new pool using only dice that satisfy the condition. |
| `reroll` | `reroll pool (@ == X) -> p2` | Replaces matching dice with newly rolled D6 values. |
| `count` | `count pool -> var` | Stores the number of dice in a pool. |
| `sum` | `sum pool -> var` | Stores the total of all dice values in a pool. |
| `merge` | `merge pA pB -> pC` | Combines multiple pools into one pool. |
| `keep_high` | `keep_high pool N -> p2` | Keeps the highest `N` dice from a pool. |
| `keep_low` | `keep_low pool N -> p2` | Keeps the lowest `N` dice from a pool. |
| `print` | `print var` | Prints the current variable value to the console for debugging. |

---

### 3.4 Control Flow

#### If
```warhammer
if (hit_modifier > 0)
    hit_modifier + 1 -> hit_modifier
endif
```

#### While
```warhammer
while (remaining_damage > 0)
    remaining_damage--
endwhile
```

---

### 3.5 Increment and Compound Assignment

The current compiler supports:

```warhammer
wounds_ignored++
remaining--
score += 2
score -= 1
value *= 2
```

These are internally compiled into standard expression + assignment instructions.

---

### 3.6 Property Access

The DSL currently supports **single-level** property access:

```warhammer
weapon.name
weapon.strength_value
attacker.alive_models
defender.battle_shocked
```

At runtime, `PropertyExpr` resolves properties from:

- `Map<String, Object>` values in `RuleContext`
- Java object fields through reflection

In current combat-rule integration, `EditorRuleApplicationService` mainly passes **Map-based** data for:

- `attacker`
- `defender`
- `weapon`

---

## 4. Context Variables in the Current Project

When editor-based combat rules are executed, the system automatically injects a set of runtime variables into `RuleContext`.

### 4.1 Built-in Boolean / Scalar Variables

These values are commonly available:

- `mode`
- `within_half_range`
- `remained_stationary`
- `advanced_this_turn`
- `fell_back_this_turn`
- `charged_this_turn`
- `attacker_can_fight`
- `target_has_cover`
- `blast_is_legal`
- `target_is_infantry`
- `target_is_vehicle`
- `target_is_monster`
- `target_is_character`
- `target_is_psyker`
- `weapon_bearer_count`
- `weapon_is_melee`

### 4.2 Built-in Output Variables

Rules are expected to write into these modifier outputs:

- `hit_modifier`
- `wound_modifier`
- `attacks_modifier`
- `damage_modifier`
- `ap_modifier`
- `hit_reroll`
- `wound_reroll`
- `extra_weapon_keywords`

These variables are initialized before execution and then read back by `EditorRuleApplicationService`.

### 4.3 Map-Based Runtime Objects

#### `attacker`
Available properties include:

- `attacker.name`
- `attacker.faction_name`
- `attacker.detachment_name`
- `attacker.alive_models`
- `attacker.total_models`
- `attacker.current_oc`
- `attacker.battle_shocked`
- `attacker.charged_this_turn`
- `attacker.fights_first`
- `attacker.below_half_strength`

#### `defender`
Available properties include:

- `defender.name`
- `defender.faction_name`
- `defender.detachment_name`
- `defender.alive_models`
- `defender.total_models`
- `defender.current_oc`
- `defender.battle_shocked`
- `defender.charged_this_turn`
- `defender.fights_first`
- `defender.below_half_strength`

#### `weapon`
Available properties include:

- `weapon.name`
- `weapon.description`
- `weapon.count`
- `weapon.melee`
- `weapon.range`
- `weapon.attacks`
- `weapon.skill`
- `weapon.strength`
- `weapon.ap`
- `weapon.damage`
- `weapon.strength_value`
- `weapon.ap_value`
- `weapon.damage_value`

---

## 5. Standard Use Cases

### Case A: Basic Hit Roll
```warhammer
# Input: number, bs
roll number -> dice_pool
filter dice_pool (@ >= bs) -> hit_pool
count hit_pool -> hits
```

This is also close to the built-in example file in `resources/dsl/dsl_basic_roll.rule`.

---

### Case B: Add a Hit Modifier in the Rule Editor Runtime
```warhammer
if (within_half_range)
    hit_modifier + 1 -> hit_modifier
endif
```

This script modifies the final hit roll when the attacker is within half range.

---

### Case C: Grant AP Bonus Against Vehicles
```warhammer
if (target_is_vehicle)
    ap_modifier - 1 -> ap_modifier
endif
```

This is a practical example of how editor-driven modifiers can be applied during attack resolution.

---

### Case D: Add Extra Weapon Keywords
```warhammer
if (target_is_monster)
    "ANTI-MONSTER 4+" -> extra_weapon_keywords
endif
```

The current runtime reads `extra_weapon_keywords` back as a string modifier.

---

### Case E: Conditional Reroll Output
```warhammer
if (remained_stationary && !weapon_is_melee)
    1 -> hit_reroll
endif
```

In current project usage:

- `0` means no reroll
- `1` usually represents reroll ones
- `2` usually represents a stronger reroll mode

These values are interpreted by the editor/combat integration layer.

---

### Case F: Use Weapon and Unit Data Together
```warhammer
if (weapon.strength_value >= 8 && defender.below_half_strength)
    wound_modifier + 1 -> wound_modifier
endif
```

This shows how the DSL can combine weapon stats and unit-state data in a readable way.

---

## 6. Rule Editor Integration

A major difference from the earlier DSL concept is that the current project does **not** use the DSL only as a standalone script sandbox.

It is now tightly integrated with the **Rule Editor**.

### Current workflow

1. A designer creates or edits a rule in `RuleEditor.fxml`
2. `RuleEditorService` stores the rule definition
3. `VisualVmScriptBuilder` can generate a DSL script from visual options
4. `VMService` loads the script into the VM runtime
5. `EditorRuleApplicationService` executes matching rules during combat
6. The resulting modifier variables are converted into `EditorRuleModifiers`

This means the DSL now functions as a **runtime rule backend** for custom combat effects rather than only as a manual scripting tool.

---

## 7. System Constraints

During the current development phase, the following limitations apply:

1. **Integer-first arithmetic**  
   Arithmetic expressions are evaluated as integers. This is the practical numeric model used by the parser and expression runtime.

2. **D6-only roll generation**  
   `roll` always generates D6 results.

3. **Single-level property access only**  
   `object.property` is supported, but deeper nesting such as `a.b.c` is not supported.

4. **No function calls**  
   The DSL currently supports expressions and instructions only. There are no user-defined functions.

5. **No variable scope separation**  
   All variables live in the same shared `RuleContext`.

6. **No `else` block support**  
   `if ... endif` is supported, but `else` is not currently implemented.

7. **Limited comparison set**  
   The parser currently supports `==`, `>`, `>=`, `<`, and `<=`. A dedicated `!=` operator is not currently implemented.

8. **Pool conditions rely on `@`**  
   Inside `filter` and `reroll`, `@` represents the current die value. Outside pool-processing instructions, `@` should not be used.

9. **Runtime failures occur on missing variables/properties**  
   Accessing undefined variables or missing properties raises runtime errors wrapped as `DSLException`.

---

## 8. Error Handling

The system provides explicit feedback through `RuleResult`.

If a script fails during compilation or execution, the error message includes:

- error type
- line number
- original source line

Example format:

```text
[Runtime Error at Line 4]: Property 'strength_value' not found in Map 'weapon'
  --> Source: "weapon.strength_value > 7 -> strong_weapon"
```

This makes it much easier to debug editor-generated rules and hand-written `.rule` files.

---

## 9. Developer Quick Start

### Load a Rule Directly
```java
RuleContext ctx = new RuleContext();
ctx.set("number", 10);
ctx.set("bs", 3);

VMService.loadRule(
    "MyCombatRule",
    """
    roll number -> dice_pool
    filter dice_pool (@ >= bs) -> hit_pool
    count hit_pool -> hits
    """
);

RuleResult result = VMService.run("MyCombatRule", ctx);

if (result.isSuccess()) {
    System.out.println("Hits: " + result.getValue("hits"));
} else {
    System.err.println(result.getError());
}
```

### Load Built-in Rule Files
```java
VMService.loadFolder(Path.of("src/main/resources/dsl/"));
```

This is also what `Main.java` does during application startup.

---

## 10. Summary

In the current project, the WH40K EasyCombat DSL system is best understood as a **VM-backed combat rule layer** that supports:

- built-in `.rule` scripts
- editor-generated custom rules
- dynamic combat modifiers
- runtime integration with auto-battle and combat services
- line-numbered compile/runtime error reporting

Rather than replacing the entire combat engine, it acts as a flexible extension layer that allows the project to evolve rule behavior without constantly rewriting core Java combat code.
