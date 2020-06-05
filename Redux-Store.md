```javascript
initial_state = {
    ws: null,
    ruleTable: [
	{
		index: 0,
	        title: "",
	        description: "",
	        tags: [],  // array of tag names from tagTable
                checkForFilesFolders: [""], 
                checkForFilesFoldersConstraints: "INCLUDE", // or EXCLUDE.
                processFilesFolders: "WITHIN", // BETWEEN or MIXED
                quantifierXPathQuery: [""],
                constraintXPathQuery: [""],

                quantifierQueryType: "", // when processFilesFolders is MIXED: FIND_FROM_TEXT or RETURN_TO_BASE
                constraintQueryType: "",

	        grammar: "",  // the rule written in the RulePad grammar, not required

	        rulePanelState: {
	            editMode: false,
	            title: "",
	            description: "",
	            ruleTags: [],
	            folderConstraint: "",
	            filesFolders: [],
	            constraintXPath: "",
	            quantifierXPath: "",
	            autoCompleteArray: [{text: "", id: ""}],
	            graphicalEditorState: {guiTree: {...initial_graphicalElementTree}, guiElements: {...initial_graphicalElements}, ruleType: ""}
	        },
	        xPathQueryResult: [
                    {
	                data: {
	                    quantifierResult: [{filePath: "", snippet: "", xml: {fileName: "", xml: ""}}], // filePath and xml.fileName are the same, except for a '/', xml is sent to the server as a whole object
    	                    satisfied: 0,
	                    satisfiedResult: [],
	                    violated: 0,
	                    violatedResult: [],
	                },
	                filePath: ""
                     }
	         ]
	}
    ],
    tagTable: [{tagName: "", detail: ""}],
    xmlFiles: [{filePath: "", xml: ""}],
    projectHierarchy: {
	    children:  [{canonicalPath:"",fileName: "", fileType: "", isDirectory: false, name: "", parent:""},{}],
	    properties: {
		    canonicalPath: "",
			isDirectory:  true,
			name: "",
			parent:  ""
		}
    },
    projectPath: "",
    currentHash: ["index"],
    ignoreFileChange: false,
    displayEditRuleTutorial: true, // display the tour guide for edit rule
    message: "init",
    openFilePath: "",
    hashManager: {
        history: ["#/index"],
        activeHashIndex: 0,
        forwardDisable: "disabled",
        backDisable: "disabled",
        clickedOnButtons: false // used only in the reducer
    },
    
    rulePadState: {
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

        graphicalEditorState: {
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
| [WebSocketManager](https://github.com/devuxd/active-doc-client/wiki/WebSocketManager) | ignoreFile, message | ws, projectHierarchy, projectPath, ruleTable, tagTable, openFilePath, ignoreFile, newOrEditRule (partial), xmlFiles |
| HeaderBar | tagTable, hash, ws, ignoreFile, openFilePath, projectPath | tagTable |
| NavBar | hashManager | hash, hashManager |
| RulePad| ruleTable, tagTable, xmlFiles, ws, projectHierarchy, newOrEditRule, message, displayEditRuleTutorial | ignoreFile, newOrEditRule, ruleTable, newOrEditRule |
| RulePanel | ruleTable, tagTable, hash, ws, message | ignoreFile, ruleTable, newOrEditRule |
| RuleTable | newOrEditRule, ruleTable, hash | ruleTable, newOrEditRule | 
| TableOfContents | ruleTable, tagTable, hash | ruleTable, newOrEditRule | 
| GraphicalEditor | ruleTable, ws, newOrEditRule | newOrEditRule, ruleTable |
| GenerateXPath | ws | newOrEditRule |



