
# FAQ

### Why not ffmpeg?
I don't know. I'm familiar with handbrake though. If you need the capabilities from ffmpeg, write a plugin and let me know so that I can code the necessary changes.

### Why Java and not some script language like Bash?
I'm faster at coding in Java than bash. Simple as that.

### You speak of cluster. Do I need 3 Nodes to form a quorum?
No, you can run it on a single node. I keep things rather simple. If you use multiple nodes however, you need to provide some sort of common storage where every node writes to the same data volume.

### What about split-brain?
Your problem. I don't consider this data to be really essential, as long the input/output folders are not the actual library.

### I have a different workflow!
Fine! I made the workflow completely replaceable. You just have to code it by yourself...
