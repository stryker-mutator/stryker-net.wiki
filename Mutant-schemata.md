Stryker.NET chose to work with mutant schemata. This created a number of challenges.

## Compile errors
Some mutations result in compile errors like the one below.

``` csharp
if (Environment.GetEnvironmentVariable("ActiveMutation") == "1") {
  return "hello " - "world"; // mutated code
} else {
  return "hello " + "world"; // original code
}
```

We chose to accept the fact that not all mutations can be compiled. So mutators don't have to take compile errors in account. This keeps the mutators as simple as possible.

The framework itself should handle the compile errors. 

This is done by rollbacking all mutations that result in compile errors. The mutant that linked to that piece of code gets the status `builderror`.

`compile` → `remove compile error codes` → `compile 2nd time`

## Scope
The scope of some variables can change by placing it insite an if statement. This results in compile errors.

``` csharp
if (Environment.GetEnvironmentVariable("ActiveMutation") == "1") {
  int i = 0; // mutated code
} else {
  int i = 99; // original code
}
return i;
```

This kind of errors cannot be rollbacked becouse the location of the diagnostic error will be the return statement. The location of the actual code that causes the error will be somewhere else.

This can be solved by using ternary statements instead of if statements.

``` csharp
int i = Environment.GetEnvironmentVariable("ActiveMutation") == "1" ? 0 : 99;
return i;
```

That means the framework has to work out on its own how a mutation should be placed inside the users code. 
* Using an if statement
* Using a ternary statement