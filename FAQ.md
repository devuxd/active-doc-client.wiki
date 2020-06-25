### Are the tags produced by the algorithm or the user input?
The tags are currently defined by users. Users can add new tags in RulePad.
The description of the tag can also be updated in the tool.
The data is then stored in `tagTable.json`. E.g., [here](https://github.com/devuxd/CrowdCoding-ActiveDocumentation/blob/learningDR/tagTable.json). Alternatively, tags can be directly added/edited in this file (the data is not yet validated and incorrect formats may break the tool).

### Is the rules on the table of contents pages provided by the user?
Similar to tags, rules are also provided by the user (yet!) and displayed in the Table of Contents and other pages (except the Mining Rules page).
Users can add new rules or update them in RulePad.
The data is then stored in `ruleTable.json`. E.g., [here](https://github.com/devuxd/CrowdCoding-ActiveDocumentation/blob/learningDR/ruleTable.json). Alternatively, rules can be directly added/edited in this file (the data is not yet validated and incorrect formats may break the tool).

### What does the TNR mean on the mined design Rules page?
TNR stands for “top-k non-redundant association rules” (See [here](https://www.philippe-fournier-viger.com/spmf/TopKNonRedundantAssociationRules.php#:~:text=TNR%20is%20an%20algorithm%20for,appearing%20in%20a%20transaction%20database.&text=Because%20other%20association%20rule%20mining,%2C%20which%20is%20time%20consuming)). However, due to performance issues, we didn’t continue using this algorithm and it is deprecated.

### What is the meaning of “Show Mined Rules (Dangerous)” in red letters in “View Existing Mined Rules”?
This feature is created to debug the UI and avoid executing the mining algorithm and save time.
Using this feature, the tool reads the existing data in `learningDR` directory. As there might be errors in the files or missing files, it is marked as dangerous. If you are trying to work on the mining algorithm, this feature is not useful. But if you want to improve the UI, this feature saves time and thus is useful.

### How Active Documentation updates its record/display for which rules are being violated?
For each rule, two queries are stored. The first query, quantifier, looks for places in code where the rule must be applied. The second query, constraint, defines how the rule should be applied. That is, the constraint query checks if those code snippets that should follow the rule, also follow the constraints of the rule. 
For example, consider the following example: “classes that extend `command` must have an `execute` method”.  Here the rule applies to classes that extend `command` and these code elements must have `execute` methods. So, the quantifier query looks for “classes that extend `command`” and the constraint query looks for  “classes that extend `command` and have `execute` methods”.
The result of the constraint query determines the examples of the rule. The divergence in the results of these two queries determines the violation of the rule.
Upon a change in the code, the two queries are run against the updated code, and ActiveDocumentation updates the results. 