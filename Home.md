# Issues:

## Azure:

1. After destroy instances, the OS image disk is still there.
  (update on this: looks like it is a deferred op from Azure side, not sure about if you re-apply immediately)

2. Should search on image name other than label.
3. Can't deploy multiple instances in one go (mentioned on upstream issues).
 
