# Rules
Rules are the heart of the modding system. Everything from terrain to actors are defined by them. To see what kind of rules exist, visit the [[Documentation]]. Please note that the documentation is up-to-date regarding latest `master`. Therefore, make sure to use the latest version as well.

If you are modding on one of the releases, no problem! You can generate your very own documentation file by executing the `DocWriter` in the game directory. After that, a `Documentation.html` file should appear.
## Addendum: General structure of files
A rule is an interpreted line that looks like this:
```
examplerule@one=2
```
Rules are following one specific structure (where `[]` means the part in braces is optional):
```
<key>[@<specification>]=[<value>]
```
Rules are read into the game in the order they are declared (this also applies to the files where they are in). Also, in most cases rules need to be unique regarding their `key` and `specification`. While the `key` part of a rule is used to interpret its value, the `specification` can be chosen freely.
Rules can also have hierarchy. This is used to group rules together:
```
imaparent=
	imachild@1=hey
	imachild@2=hi
	imachild@3=hello
```