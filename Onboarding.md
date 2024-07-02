## Learn how to work with ActiveDocumentation

The purpose is to get you started with ActiveDocumentation after the setup.

#### Goal: Document your first design rule
1. Find a Java project that interest you.
2. Find a design rule applicable to a part of the codebase
3. Document the design rule in the tool
4. Identify where in the code the rule applied. If violated:
  * Modify the code violating the design rule OR 
  * Fix the design rule. 
5. Repeat step 4 until there is no violation.

***


### What is a design rule?


When writing code, developers make design decisions choosing between alternatives, formulating design rules specifying constraints to ensure that code is consistent with the design. Violating these constraints causes code to decay and drift from the originally intended design, which may alter the code's behavior, reduce its maintainability, or prevent extensibility. 

Design rules vary in their scope and complexity. Some may manifest as statement-level constraints. For example, consider an application in which data is persisted. To ensure correct retrieval of persisted data in concurrently executing code, a design rule might impose immediate persistence, requiring a specific method call to immediately save data:

> `Save()` calls should always be committed immediately.
> IF the `Save()` method of the persistence library is called, THEN the `now()` method must be followed immediately.
> ```Java
> ofy().save().entity(this).now()
> ```

Design rules may also manifest as constraints on how classes or methods are declared. For example, in order for specific data to be persisted as expected, a design rule might dictate that all subclasses must be persisted by requiring a specific annotation:

> Artifacts should be marked for persistence with Entity annotations.
> IF an object is an artifact subclass, THEN it needs to be an entity marked with `@Subclass`.
> ```Java
> @Subclass(index=true)
> public class ADT extends Artifact { ... }
> ```

Design rules may also express higher-level constraints, such as an architectural style. High-level design rules may be decomposed into lower-level design rules that can then be directly checked.
For example, adopting a sharded architectural style might be expressed through several rules. One might specify a constraint to create intermediate classes (a Command) to capture communication between shards and a second might specify how sharded commands are executed.

> All microtask commands must be handled by \code{Command} subclasses.
> IF a method is a `static` method on Command, THEN it should implement its behavior by constructing a new `Command` subclass instance. 
> ```Java
> public abstract class FunctionCommand extends Command {
>     public static FunctionCommand create(...) {
>         return new Create(...); 
>     }
>     protected static class Create extends FunctionCommand {
>         ...
>     }
>     ...
> }
> ```

> `Commands` must implement `execute`.
> IF a class is a subclass of `Command`, THEN it must implement execute.
> ```Java
> public abstract class ADTCommand extends Command {
>     protected static class Create extends ADTCommand {
>         public void execute(Function funct, String projectId) { ... }
>         ...
>     }
> ...
> }
> ```


Design rules can be expressed through an IF/THEN structure. This structure specifies _when_ and _how_ it should apply. 

***
