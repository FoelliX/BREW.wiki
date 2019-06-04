# 1. Setup a Benchmark
- Open the *File* menu
	- Click on *Load File..* and choose an application  
	OR
	- Click on *Load Folder..* and select a directory containing a set of apps
- Deselect testcases you do not want to run.
- To build an inter-app testcase activate the initial app and enter all other apps' IDs in the last column (*Combine with IDs*). Deactivate the other apps.

![select&combine](https://raw.githubusercontent.com/wiki/FoelliX/BREW/images/selectcombine.png)

- Click on *Next* (Green Right-Arrow in the toolbar)
- On the next screen specify which statements are sources and sinks. There exist two options to do so:
  - manually by selecting the checkboxes  
  OR
  - click on *Preselect Sources & Sinks based on SuSi*.  
  ![SuSi](https://raw.githubusercontent.com/wiki/FoelliX/BREW/images/SuSi.png)
- Sources & Sinks can be combined by entering appropiate IDs in the *Combine with IDs* column. This makes sense if multiple statements may be expectable as source for the same resource, for example.
- Click on *Next* (Green Right-Arrow in the toolbar)
- Finally, decide which of the generated benchmark cases should be found (*True Positive*) and which should *not* be found (*False Positive*).
- The setup is done. Feel free to save the benchmark.

# 2. Load & Execute a Benchmark
- Open the *File* menu
	- Click *Open..* and choose the benchmark you want to load. You can also add another benchmark to an already opened one by clicking on *Add..*.
- Click on *Next* (Green Right-Arrow in the toolbar)
- Click on *Next* again
- Click on *Run Benchmark*  
  ![Green Play Button](https://raw.githubusercontent.com/wiki/FoelliX/BREW/images/run.png)

# Refine a benchmark
To refine a benchmark just open one (see **2.**) and edit it as described for a new one (see **1.**).