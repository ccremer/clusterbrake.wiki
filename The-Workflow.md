# The Workflow
Alright this is the important stuff. The default workflow expects 2 input folders, 1 temporary folder and 1 output folder. The configuration is in another  folder.

## Example Directory structure
as used in the Docker image.
```
/
+-- input
|   +-- auto
|   |   +-- movie1
|   |   |   +-- movie1.mkv
|   |   +-- movie2.avi
|   +-- manual
|   |   +-- hd.x265
|   |   |   +-- movie3.mp4
+-- output
+-- opt
|   +-- clusterbrake
|   |   +-- clusterbrake-*.jar
|   |   +-- clusterbrake.properties
|   |   +-- lib
|   |   |   +-- <more jar files>
+-- config
|   +-- common.properties
|   +-- common.workflow.properties
|   +-- queue.json
|   +-- finished.json
+-- templates
|   +-- auto.conf
|   +-- hd.x265.conf
+-- tmp
|   +-- clusterbrake
```
## The workflow in a chart
![](workflow.png)
Longer explanation and pitfalls:
* First, the 'manual' input folder is being chosen. It will recursively look for movie files which have typical movie filename extensions (mkv, mp4, avi, ...). **BUT**: The top directory name directly under ``/input/manual`` must match exactly as the template name. Example: all videos recursively under ``/input/manual/hd.x265`` will have the template ``/templates/hd.x265.conf`` applied. Files directly in ``/input/manual`` will be ignored. If the template does not exist or is not readable, the videos in that folder will be skipped.
* The videos in 'manual' will only be picked if not another node is currently encoding it or it is not already converted. Additionally, the videos must pass the constraints (filesize or time-window).
* If there is no video in 'manual', the 'auto' input folder is being scanned. This time, every movie file inside this folder will be picked for queuing. Every movie gets the template ``/templates/auto.conf`` (if not reconfigured in ``/config/common.workflow.properties``)
* The queued job is being written to the temporary folder ``/tmp/clusterbrake``. **WARNING**: Be sure that the temp dir has no other content! The whole directory will be cleaned after encoding.
* The output file is being moved from temp dir to the output folder, with same folder structure as in ``/input/manual`` or ``/input/auto``
* If there is already a file named exactly as the new file, a timestamp will be added to the filename. Though this should only happen under certain circumstances...
* If you enabled source deletion, the source file will be deleted, otherwise just marked as finished and it won't be queued the next time
* Repeat this procedure for as long as java is running.