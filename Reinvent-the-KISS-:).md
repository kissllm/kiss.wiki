Welcome to the kiss wiki!

### For every one's handling their operating system transparently
## This Edition of kiss package manager has the following features
### 1. Added line number tracing for locating where your script failed
```
// func_name "$argument_00" "$argument_01"
```
Output:
0834 func_caller 0234 func_name $key value

### 2. Added parameter name to positional arguments, so you know what you are doing
```
func_name() {
    local var_00="${1:?"Must provide var_00, it's for some reason ..."}"
}
```
### 3. Added a local and sub command return mechanism to handle complexity
```
local var=
var="$(// delegate -- func_name "$argument_00")" ||
    // war 'func_name' "failed to return var"
```
### 4. Constructed an independent environment for kiss package manager
```
3 t   ~/tmp> kiss
4 t k ~/tmp> 
```
Shell prompt meaning

4 t k ~/tmp> 

4 -- SH_LVL == 4

t -- in tmux environment == true

k -- in kiss environment  == true

~/tmp -- working path

```
4 t k ~/tmp> p acl
4 t k ~/tmp> Pick up from the following repos, please ...
``` 
