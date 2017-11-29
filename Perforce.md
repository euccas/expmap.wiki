# p4 sync

- p4 sync # sync the whole client
- p4 sync ... # sync current folder
- p4 sync <file path> # sync the specified file
- p4 sync ...@<changelist> # sync to a changelist
- p4 sync ...#<revision> # sync to a revision
- p4 sync -n ... # list files will be synced, but don't really do the sync

# p4 changes

- p4 changes ... # list the changes in the current foloder
- p4 changes -m1 ... # list the latest change
- p4 changes ...#have # list changes in the local
- p4 changes -m1 ...#have # list the current latest change in the local
- p4 changes -c <client> # list the changes of the specified p4 client

