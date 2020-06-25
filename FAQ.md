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