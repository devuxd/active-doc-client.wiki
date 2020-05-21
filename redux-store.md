```javascript
initial_state = {
    ws: null,
    ruleTable: [
	{
		index: 0,
	        title: "",
	        description: "",
	        tags: [],
	        grammar: "",
	        ruleType: {constraint: "NONE", checkFor: [], type: "WITHIN"},
	        quantifier: {detail: "", command: ""},
	        constraint: {detail: "", command: ""},
	        rulePanelState: {
	            editMode: false,
	            title: "",
	            description: "",
	            ruleTags: [],
	            folderConstraint: "",
	            filesFolders: [],
	            constraintXPath: "",
	            quantifierXPath: "",
	            autoCompleteArray: [],
	            activeTab: 0,
	            guiState: {guiTree: {...initial_graphicalElementTree}, guiElements: {...initial_graphicalElements}, ruleType: ""}
	        },
	        xPathQueryResult: [
	            data: {
	                quantifierResult: [{filePath: "", snippet: "", xml: {fileName: "", xml: ""}}]
	                satisfied: 0,
	                satisfiedResult: [],
	                violated: 0,
	                violatedResult: [],
	            }
	            filePath: ""
	         ]
	}
    ],
    tagTable: [],
    xmlFiles: [],
    projectHierarchy: {},
    hash: ["index"],
    ignoreFile: false,
    displayEditRuleTutorial: true, // display the tour guide for edit rule
    message: "init",
    filePath: "",
    hashManager: {
        history: ["#/index"],
        clicked: false,
        activeHash: 0,
        forwardDisable: "disabled",
        backDisable: "disabled"
    },
    
    // rulePadState
    newOrEditRule: {
        isEditMode: false,
        title: "",
        description: "",
        ruleTags: [],
        folderConstraint: "",
        filesFolders: [],

        autoCompleteArray: [],
        quantifierXPath: "", // only produced by autoComplete grammar
        constraintXPath: "", // only produced by autoComplete grammar
        sentMessages: [],
        receivedMessages: [],

        guiState: {
            ruleType: "", // "Must" or "MustBeEqualTo"
            guiTree: {...initial_graphicalElementTree},
            guiElements: {...initial_graphicalElements}
        }
    }
};
```





| Class Name | Read Store Data | Edit Store Data |
|--|--|--|
| App | hash | hash |
| [WebSocketManager](https://github.com/devuxd/active-doc-client/wiki/WebSocketManager) | ignoreFile, message | ws, projectHierarchy, ruleTable, tagTable, filePath, ignoreFile, newOrEditRule (partial), xmlFiles |
| HeaderBar | tagTable, hash, ws, ignoreFile, filePath, projectHierarchy | tagTable |
| NavBar | hash | hash |
| RulePad| ruleTable, tagTable, xmlFiles, ws, projectHierarchy, newOrEditRule, message, displayEditRuleTutorial | ignoreFile, newOrEditRule, ruleTable, newOrEditRule |
| RulePanel | ruleTable, tagTable, hash, ws, message | ignoreFile, ruleTable, newOrEditRule |
| RuleTable | newOrEditRule, ruleTable, hash | ruleTable, newOrEditRule | 
| TableOfContents | ruleTable, tagTable, hash | ruleTable, newOrEditRule | 
| GraphicalEditor | ruleTable, ws, newOrEditRule | newOrEditRule, ruleTable |
| GenerateXPath | ws | newOrEditRule |



