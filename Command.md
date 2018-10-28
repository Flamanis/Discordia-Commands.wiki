# Command

Properties | Type | Description
---------- | ---- | -----------
name | String | The name of the command
func | Function | The function to run when the command is called
aliases | String Table | A list of aliases for the command
ignoreCase | Bool | Says if the command can run in any CasE
description | String | A description for the command, used for help commands
longDescription | String | Long description for the command
usage | String | Usage note
preconditions | PreconditionOptions Table | List of preconditions to check before running command
optionalParams | Bool | Defaults all parameters optional. Defaults to false
optionalParameters | ^ | ^
runoff | Bool | Can arguments provided exceed arguments in command. Automatically set to true if you use varags (...)
params | ParameterOptions Table | Table of parameter options. Choose specific parameters by name or position.
parameters | ^ | ^




# ParameterOptions - Bool/Table

If you use a bool, that sets the optional flag only. 

You can also set the keys of the different options below to their positional index instead (1,2,3)

Name | Type | Description
---- | ---- | -------- 
optional | Bool | Is the parameter optional? Defaults to optionalParams.
type | String | The type this parameter should attempt to be converted to. Command fails if conversion fails. Defaults to String
remainder | Bool | Will this parameter capture the remainder of the text? LAST PARAMETER ONLY!




# PreconditionOptions - String/Table

If you use a string, you can't provide args.

You can also set the keys of the different options below to their positional index instead (1,2,3)

Name | Type | Description
---- | ---- | ---------- 
name | String | The precondition to use
args | Anything | Arguments to provide to the precondition.