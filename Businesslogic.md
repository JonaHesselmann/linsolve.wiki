The Business Logic implements the important code for Calculation and Storing data like the Stores and the Parsers

# Stores

## DropdownStore


# dropdownStore

<a name="useDropdownStore"></a>

## useDropdownStore : <code>StoreDefinition.&lt;&quot;dropdown&quot;, {isOpen: boolean}, {}, {toggleDropdown(): void}&gt;</code>
This inits the Dropdownstore with the preset state

**Kind**: global constant
## `toggleDropdown()`

Toggles the State of the Dropdown

## MathematicalSolutionStore

# mathematicalSolutionStore

## `export const useMathematicalSolution = defineStore('mathematicalSolution',`

Constructor for the Store


## `getRawArray(array)`

Returns the Array

* **Parameters:** `array` — unchanged Array
* **Returns:** `*` — - Array

## `async solveProblem (problemKind, data)`

Solves the Problem

* **Parameters:**
    * `{String` — Chooses the Solver
    * `{String` — The Problem to be solved
* **Returns:** `Promise<void>` — 

## UseEditorStore

# useEditorStore

## Constants

<dl>
<dt><a href="#gmplKeywords">gmplKeywords</a> : <code>Array.&lt;string&gt;</code></dt>
<dd><p>valid Keywords</p>
</dd>
<dt><a href="#gmplCustomHighlight">gmplCustomHighlight</a> : <code>HighlightStyle</code></dt>
<dd><p>Constructor</p>
</dd>
</dl>

<a name="gmplKeywords"></a>

## gmplKeywords : <code>Array.&lt;string&gt;</code>
valid Keywords

**Kind**: global constant  
<a name="gmplCustomHighlight"></a>

## gmplCustomHighlight : <code>HighlightStyle</code>
Constructor

**Kind**: global constant  
## LanguageStore


## `export const languageStore = defineStore('i18n',`

Defines a new languageStore


## `setLocale(locale)`

setter for the locale

 * **Parameters:** `locale` — -the locale to change to

## Optimisationstore



## `export const useOptimizationStore = defineStore('optimization',`

Defining a new store to manage the state and actions related to optimization problems


## `selectedOptimizationLabel(state)`

Returns a human-readable label for the selected optimization ('Minimization' or 'Maximization')

 * **Parameters:** `state` — - State as input
 * **Returns:** `string` — -Human-readable label

## `getObjectiveFunction()`

returns the Constraints as Strings

 * **Returns:** `string` — 

## `getProblemBounds()`

Get Bounds

 * **Returns:** `Array` — - The bounds of the problem

## `selectOptimization(option)`

Setter for the Option

 * **Parameters:** `option` — the choosen option(valid options are minimization or maximization)

## `addVariables(condition)`

Add all Variables that are used in the condition

 * **Parameters:** `condition` — `String` — - the Condition to be added

## `addBound(upperBound, lowerBound, variable)`

Add new Bound

 * **Parameters:**
   * `upperBound` — Upper Bound
   * `lowerBound` — Lower Bound
   * `variable` — the Variable

## `addConstraint()`

Action to add a new constraint to the list of constraints

## `removeConstraint(id)`

removes the Constraint by ID

 * **Parameters:** `id` — ID of the Constraint to be deleted

## `setObjectiveFunction(objectiveFunc)`

Setter for the Objectivefuction

 * **Parameters:** `objectiveFunc` — new objective function

## `updateConstraint(id, content)`

Updates the Constraint of the given Constraint

 * **Parameters:**
   * `id` — the ID of the Constraint to be updated
   * `content` — - the new content

## `deleteConstraint()`

Deletes the Constraint on the stack

