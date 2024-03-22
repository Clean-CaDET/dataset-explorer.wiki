The DataSet Explorer web application should allow a group of annotators to quickly and easily use the following functionalities:

1. **Dataset CRUD operations** - DSE tool allows users to (1) create, (2) read, (3) update and (4) delete datasets. While creating the dataset, the user can select code smells that were previously created within the annotation schema (see _Annotation Schema CRUD_). <br>Watch a [video](https://1drv.ms/u/s!ApFRm5XMF8KXhMksGP6pJv6O21i3UA?e=6uLEfh) demonstrating this functionality.<br><br>
2. **Annotation schema CRUD operations** - DSE tool allows users to (1) create, (2) read, (3) update and (4) delete code smells and their heuristics and severities. <br>Watch a [video](https://1drv.ms/u/s!ApFRm5XMF8KXhMktB-qCA7l7mgFcqQ?e=lgjm9l) demonstrating this functionality.<br><br>
3. **Search/filter datasets and annotation schema** - DSE tool allows users to (1) search datasets, code smells and their heuristics and severities, and (2) filter code smells by code snippet type (function/class). <br>Watch a [video](https://1drv.ms/u/s!ApFRm5XMF8KXhMkvSYg2nLT_6vrB_w?e=hAkSsH) demonstrating this functionality.<br><br>
4. **Project CRUD operations** - DSE tool allows users to (1) add projects to dataset, (2) read, (3) update and (4) delete projects.<br>
Important notes for project creation:<br>
* Users must provide URL to GitHub repository containing '....../tree/commit'. The tool will process the project and provide instances (functions/classes) to be annotated.
* Users can specify the folders to be ignored by the tool. Instances from the specified folder will not be processed.
* Users can specify the percentage or number of instances to be processed by the tool (default setting is 100% percentage).
* Users can set the metric filters to filter the instances that the tool will process. The tool provides the list of metrics for each code smell chosen when creating the dataset (see _Dataset CRUD_). User sets MIN and/or MAX values for chosen metrics. The tool will process instances that satisfy the given filters. For example, the user does not want to annotate instances shorter than 10 lines of code, so he can specify a filter where the MIN value for the number of lines of code is set to 10.
* After the project is processed, the user will see the instances to be annotated for each code smell
<br>Watch a [video](https://1drv.ms/u/s!ApFRm5XMF8KXhMkwpOGweY6QAqODFg?e=5FsaDa) demonstrating this functionality.<br><br>

5. **Annotation** - DSE tool allows annotators to (1) annotate instances, (2) update annotations, (3) search and filter instances. Important steps for annotating instances:<br>
* Annotator can analyze instance by looking at the source code, structural metrics, relationships graph and related instances.
* Annotator fills the annotation form by selecting applicable heuristics, that were previously defined in the annotation schema (see _Annotation Schema CRUD_). Annotator can provide the reason for each applicable heuristic. Annotator can leave a note. Annotator chooses severity, that was previously defined in the annotation schema (see _Annotation Schema CRUD_). 
<br>Watch a [video](https://1drv.ms/u/s!ApFRm5XMF8KXhMkxNedAxXZPUhO5qA?e=NkzNES) demonstrating this functionality.<br><br>

6. **Automatic annotation** - DSE tool allows annotators to automate the annotation process by switching "Automatic annotation mode". When this mode is enabled, after the annotator annotates an instance, the DSE tool automatically switches the annotator to the next instance.
<br>Watch a [video](https://1drv.ms/u/s!ApFRm5XMF8KXhP0uj2BUYf13Dtw9aA?e=Hncx37) demonstrating this functionality.<br><br>

7. **Analysis of annotated instances** - DSE tool allows annotators to:<br>
- Determine dataset instances that require further annotations - e.g., instances that do not have enough annotations (not annotated, or those annotated by a single annotator, or where there is no consensus for the final label)
- Determine disagreeing annotations, where it is possible to see the completed annotation forms of annotators, and after the discussion of the annotators, the annotations should be changed so that the annotators agree.
<br>Watch a [video](https://1drv.ms/u/s!ApFRm5XMF8KXhP8R-dCQ5Rc5htJMiQ?e=iTkEBv) demonstrating this functionality.<br><br>

8. **Export draft dataset** - Each annotator can export their annotations (draft dataset). Draft dataset is exported as [.xlsx file](https://1drv.ms/u/s!ApFRm5XMF8KXhYMdgocXKQtaanH6Sg?e=4Z1RyC).
<br>Watch a [video](https://1drv.ms/u/s!ApFRm5XMF8KXhYMczkgxVUSkHaHAEA?e=ZupcgU) demonstrating this functionality.<br><br>

9. **Export complete dataset** - DSE allows annotators to export completely annotated dataset. Complete dataset is based on draft datasets from each annotator, so it is necessary to specify the path to the [text file](https://1drv.ms/u/s!ApFRm5XMF8KXhYQC8aJqArkuWQVx1Q?e=BKeLv4) which contains a list of those draft datasets. [Exported complete dataset](https://1drv.ms/u/s!ApFRm5XMF8KXhYQEW1BafdlEeKGdog?e=RkctRg) contains annotation files, heuristics files and metrics files.
<br>Watch a [video](https://1drv.ms/u/s!ApFRm5XMF8KXhYQDxy5Cug21lgH26w?e=rys8Np) demonstrating this functionality.