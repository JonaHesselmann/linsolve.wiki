The business logic in this project implements the core functionalities for managing the calculation process and storing data, such as stores for dropdowns, mathematical solutions, and optimization problems. It also includes parsers and the logic for handling language and editor features.

# Stores

## DropdownStore

The **DropdownStore** is responsible for managing the state of dropdowns within the application, such as whether a dropdown is open or closed.

### `dropdownStore`

<a name="useDropdownStore"></a>

## `useDropdownStore` : <code>StoreDefinition.&lt;&quot;dropdown&quot;, {isOpen: boolean}, {}, {toggleDropdown(): void}&gt;</code>

This initializes the **DropdownStore** with the preset state, which includes an `isOpen` flag to indicate whether the dropdown is currently open or closed.

**Kind:** global constant

### `toggleDropdown()`

This function toggles the state of the dropdown between open and closed. It modifies the `isOpen` state of the **DropdownStore**.

---

## MathematicalSolutionStore

The **MathematicalSolutionStore** is responsible for storing and managing data related to mathematical solutions. This store includes logic for solving problems and retrieving data arrays.

### `mathematicalSolutionStore`

<a name="useMathematicalSolution"></a>

## `export const useMathematicalSolution = defineStore('mathematicalSolution',`

This is the constructor for the **MathematicalSolutionStore**, which is used to initialize and define the store. It manages the state and actions related to mathematical problem-solving.

### `getRawArray(array)`

This function returns the given array without modifying it. It is typically used to retrieve and handle raw data before further processing.

* **Parameters:** 
  * `array` — an unchanged array passed as input.
  
* **Returns:** 
  * `*` — the unmodified array.

### `async solveProblem(problemKind, data)`

This asynchronous function is responsible for solving a mathematical problem.

* **Parameters:**
    * `{String}` — `problemKind` specifies the type of problem to be solved, determining which solver to use (e.g., GLPK or Highs).
    * `{String}` — `data` is the problem data input that needs to be processed and solved.
    
* **Returns:** 
  * `Promise<void>` — the function returns a promise that resolves when the problem has been solved. It does not return the solution directly; other methods may need to be called to access the results.

---

## UseEditorStore

The **EditorStore** manages data and behavior related to the editor interface, including highlighting and recognizing valid keywords for GMPL (GNU Math Programming Language) syntax.

### Constants

The following constants are used in the **EditorStore** for defining GMPL-specific behavior.

<dl>
<dt><a href="#gmplKeywords">gmplKeywords</a> : <code>Array.&lt;string&gt;</code></dt>
<dd><p>An array containing all valid GMPL keywords recognized by the editor.</p></dd>
<dt><a href="#gmplCustomHighlight">gmplCustomHighlight</a> : <code>HighlightStyle</code></dt>
<dd><p>A constructor function for applying custom highlighting styles to GMPL keywords in the editor.</p></dd>
</dl>

### `gmplKeywords` : <code>Array.&lt;string&gt;</code>

<a name="gmplKeywords"></a>

This constant defines an array of valid GMPL keywords. These keywords are highlighted in the editor to assist users with syntax recognition.

**Kind:** global constant  

### `gmplCustomHighlight` : <code>HighlightStyle</code>

<a name="gmplCustomHighlight"></a>

This constructor function defines the custom highlight styles used to emphasize GMPL keywords in the editor. The style makes it easier to work with GMPL code by visually distinguishing key elements.

**Kind:** global constant  

---

## LanguageStore

The **LanguageStore** handles localization and language settings within the application. It allows users to change the language and manages the current locale settings.

### `export const languageStore = defineStore('i18n',`

This defines the **LanguageStore**, which manages the internationalization (i18n) settings for the application. It stores the current language and provides functions for changing the locale.

### `setLocale(locale)`

This function sets the locale for the application, updating the current language to the one provided.

* **Parameters:** 
  * `locale` — the new locale to switch to (e.g., `en` for English, `fr` for French).

---

## OptimisationStore

The **OptimisationStore** is responsible for managing optimization problems, including setting and modifying constraints, bounds, variables, and objective functions.

### `export const useOptimizationStore = defineStore('optimization',`

This defines the **OptimizationStore**, which manages the state and actions related to solving optimization problems, such as minimization or maximization of an objective function.

### `selectedOptimizationLabel(state)`

This function returns a human-readable label for the currently selected optimization type, either "Minimization" or "Maximization."

* **Parameters:** 
  * `state` — the current state of the optimization store.
  
* **Returns:** 
  * `string` — the label for the selected optimization type.

### `getObjectiveFunction()`

This function returns the constraints in the form of strings, representing the objective function of the problem.

* **Returns:** 
  * `string` — the objective function as a string.

### `getProblemBounds()`

This function retrieves the bounds of the problem (e.g., upper and lower bounds for variables or constraints).

* **Returns:** 
  * `Array` — an array containing the bounds of the problem.

### `selectOptimization(option)`

This function sets the selected optimization type (either "minimization" or "maximization").

* **Parameters:** 
  * `option` — the chosen optimization type.

### `addVariables(condition)`

This function adds variables that are used in the given condition to the optimization problem.

* **Parameters:** 
  * `condition` — `String` — the condition string where variables are defined.

### `addBound(upperBound, lowerBound, variable)`

This function adds a new bound to a variable.

* **Parameters:** 
  * `upperBound` — the upper bound for the variable.
  * `lowerBound` — the lower bound for the variable.
  * `variable` — the variable to which the bound applies.

### `addConstraint()`

This function adds a new constraint to the list of constraints for the optimization problem.

### `removeConstraint(id)`

This function removes a constraint by its ID.

* **Parameters:** 
  * `id` — the ID of the constraint to be removed.

### `setObjectiveFunction(objectiveFunc)`

This function sets a new objective function for the optimization problem.

* **Parameters:** 
  * `objectiveFunc` — the new objective function to set.

### `updateConstraint(id, content)`

This function updates the content of an existing constraint based on its ID.

* **Parameters:** 
  * `id` — the ID of the constraint to update.
  * `content` — the new content to set for the constraint.

### `deleteConstraint()`

This function deletes the constraint that is currently at the top of the stack.
