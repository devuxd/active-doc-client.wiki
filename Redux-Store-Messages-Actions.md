All actions are unique to the caller component, except the bold ones.

Caller | Actions called (Messages)
-- | --
App | HASH
GenerateXPath | (sending a message to the server &) SEND_EXPR_STMT_XML
[WebSocketManager](https://github.com/devuxd/active-doc-client/wiki/WebSocketManager) | NEW_WS, HIERARCHY_DATA, PROJECT_PATH, UPDATE_RULE_TABLE, FILE_PATH_UPDATED, RECEIVE_EXPR_STMT_XML, UPDATE_XML_FILES, UPDATE_TAG_TABLE, **IGNORE_FILE_CHANGE**
GraphicalEditor | CHANGE_GUI_ELEMENT, CHANGE_AUTOCOMPLETE_TEXT_FROM_GUI
NavBar | CLICKED_ON_BACK (& changing the hash), CLICKED_ON_FORWARD (& changing the hash)
RulePad | SUBMIT_NEW_RULE, UPDATE_RULE, SUBMIT_NEW_TAG, CLEAR_NEW_RULE_FORM, EDIT_RULE_FORM, RECEIVE_GUI_TREE, MATCHED_MESSAGES, UPDATE_XPATHS, UPDATE_DISPLAY_EDIT_TUTORIAL, **IGNORE_FILE_CHANGE**
RulePanel | **IGNORE_FILE_CHANGE** (& sending the info of the snippet to the server), **CHANGE_EDIT_MODE**
RuleTable | **CHANGE_EDIT_MODE**
TableOfContents | **CHANGE_EDIT_MODE**