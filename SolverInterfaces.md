In this project, we use **Highs.js** and **GLPK** to solve linear programming (LP) problems. Below is an overview of the key functions and methods that are used in these two solvers, as well as their detailed usage and return types.

# Highs

**Highs.js** is a JavaScript-based LP solver that leverages WebAssembly (WASM) for high-performance linear optimization. The following functions are available for interacting with the **Highs.js** solver:

## `let highs`

This is the constructor for initializing the **Highs.js** solver. It loads the WebAssembly (WASM) file necessary for running **Highs.js**. The WASM file is retrieved from the GitHub repository, allowing the solver to run in the browser or other JavaScript environments.

## `async function solveLP(lpContent)`

This asynchronous function is responsible for solving a linear programming problem using **Highs.js**.

* **Parameters:** 
  * `lpContent` — `string` — this is the input for the LP problem in **CPLEX** format, which is a widely used format for specifying linear programming problems.
  
* **Returns:** 
  * `Promise<void>` — the function returns a promise that resolves when the problem is successfully solved. The promise is cleared when the solution process is complete, but it does not return a value itself. The actual results can be retrieved using other functions (e.g., `returnOptimalResult`).

## `function returnOptimalResult()`

This function is used to retrieve the results of the linear programming solution after it has been solved.

* **Returns:** 
  * `String[]` — an array containing the status of the solution (e.g., whether the solution is optimal or infeasible) and the result (e.g., the optimal value of the objective function).
  
* **Deprecated:** This function is marked as deprecated, meaning it may be removed or replaced in future versions. Alternative methods may be preferred for accessing solution data.

## `function returnConstraints(solution)`

This function returns an array of tuples that includes the name of each variable and its corresponding primal value (the value assigned to the variable in the solution).

* **Parameters:**
  * `solution` — the solution object returned from the solver.
  
* **Returns:** 
  * `*[]` — an array where each element is a tuple of the form `[variableName, primalValue]`. This provides insight into which variables were used in the optimal solution and their respective values.

## `function formatSolutionToArray(Sol)`

This function formats the solution into a more accessible array structure, making it easier to work with in the code.

* **Parameters:** 
  * `Sol` — the solution object that contains the results of the solved problem.
  
* **Returns:** 
  * `*[]` — a formatted array representing the solution, where columns are properly structured for further use (e.g., in tables or visualizations).

# GLPK

**GLPK (GNU Linear Programming Kit)** is another LP solver that is used in this project. However, due to limitations with importing CommonJS modules in certain JavaScript environments (Vue.js with Vite), we use a **WebWorker** to handle the GLPK operations. This allows us to run GLPK in a background thread without blocking the main JavaScript execution thread.


## `function returnVariableTable()`

This function returns a table containing all the variables from the solution. The table format is suitable for rendering or exporting.

* **Returns:** 
  * `String[[]]` — a two-dimensional array (table) of string values representing the variables and their attributes. The table might need rewriting for specific use cases, depending on the format or data requirements.

## `function returnConstrainTable()`

This function generates a table that contains the constraints from the LP problem, formatted for rendering or output. Like the variable table, it may need rewriting depending on the specific application or desired format.

* **Returns:** 
  * `*[]` — a formatted array representing the constraints and their values. The structure allows easy display or further manipulation.
  

