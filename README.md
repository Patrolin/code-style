# code-style
Documentation of different coding styles.

## Desired style - any case, any underscores
```odin
MBR :: struct {
  partitions: [4]MBR_partition
}
MBR_partition :: struct {}

MBR := MBR{} // invalid in most languages, ungreppable
partition := MBR_partition{}

getMBR :: proc() -> MBR {}
getPartition :: proc() -> MBR_partition {}
shell_escapeForDoubleQuoteString :: proc() {}
```
## My old style - forced type/var case, any field/proc case, forced proc underscores
```odin
MBR :: struct {
  partitions: [4]MBR_partition
}
MBR_partition :: struct {}

mbr := MBR{}
partition := MBR_partition{}

get_mbr :: proc() -> MBR {}
get_partition :: proc() -> MBR_partition {}
shell_escape_for_double_quote_string :: proc() {}
```
## Casey's style - forced type/proc case, any field/var case, any underscores
```odin
mbr :: struct {
  Partitions: [4]mbr_partition
}
mbr_partition :: struct {}

MBR := mbr{}
partition := mbr_partition{}

GetMBR :: proc() -> mbr {}
GetPartition :: proc() -> mbr_partition {}
ShellEscapeForDoubleQuoteString :: proc() {}
```
## Compromise style - forced type case, any field/var/proc case, any underscores
```odin
disk_MBR :: struct {
  partitions: [4]disk_MBR_partition
}
disk_MBR_partition :: struct {}

MBR := disk_MBR{}
partition := disk_MBR_partition{}

getMBR :: proc() -> disk_MBR {}
getPartition :: proc() -> disk_MBR_partition {}
shell_escapeForDoubleQuoteString :: proc() {}
```
## Cop out style - any case, any underscores
```odin
MBR_t :: struct {
  partitions: [4]mbr_partition
}
MBR_partition_t :: struct {}

MBR := MBR_t{}
partition := MBR_partition_t{}

getMBR :: proc() -> MBR_t {}
getPartition :: proc() -> MBR_partition_t {}
shell_escapeForDoubleQuoteString :: proc() {}
```
