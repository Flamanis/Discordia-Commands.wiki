# Methods
Every method returns the Command itself, allowing you to chain calls in one line.

Method | Parameters | Function
---- | ---- | ----
AddAliases | String/String Table | Adds a list of aliases to the command, updating the manager if there are no duplicates.
RemoveAliases | String/String Table | Removes a list of aliases from the command, updating the manager if any were actually removed.
SetDescription | String | Sets the description of the command. Useful for help commands.
SetLongDescription | String | Sets the long description of the command. Useful for help commands.
SetUsage | String | Sets the usage of the command. Useful for help commands.
SetIgnoreCase | Bool | Sets the case sensitivity of the command, updating the module if changed. 
SetParameterOptions | ParameterOptions Table | Sets individual parameter options. References specific parameters using the key, can reference by name or position.
AddPreconditions | PreconditionOptions Table | Adds specified preconditions with args to the command.



# Properties

Property | Type | Description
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
runoff | Bool | Can arguments provided exceed arguments in command. Automatically set to true if you use varags (...)
params | ParameterOptions Table | Table of parameter options. Choose specific parameters by name or position.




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

You can also set the keys of the different options below to their positional index instead (1,2)

Name | Type | Description
---- | ---- | ---------- 
name | String | The precondition to use
args | Anything | Arguments to provide to the precondition.