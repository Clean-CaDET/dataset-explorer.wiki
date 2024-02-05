The DataSet Explorer web application should allow a group of annotators to quickly and easily use the following functionalities:

1. [Dataset CRUD](https://1drv.ms/u/s!ApFRm5XMF8KXhMksGP6pJv6O21i3UA?e=6uLEfh) - DSE tool allows users to (1) create, (2) read, (3) update and (4) delete datasets. While creating the dataset, the user can select code smells that were previously created within the annotation schema (see _Annotation Schema CRUD_).
2. [Annotation Schema CRUD](https://1drv.ms/u/s!ApFRm5XMF8KXhMktB-qCA7l7mgFcqQ?e=lgjm9l) - DSE tool allows users to (1) create, (2) read, (3) update and (4) delete code smells and their heuristics and severities.
3. [Search/filter datasets and annotation schema](https://1drv.ms/u/s!ApFRm5XMF8KXhMkvSYg2nLT_6vrB_w?e=hAkSsH) - DSE tool allows users to (1) search datasets, code smells and their heuristics and severities, and (2) filter code smells by code snippet type (function/class).
4. [Project CRUD](https://1drv.ms/u/s!ApFRm5XMF8KXhMkwpOGweY6QAqODFg?e=5FsaDa) - DSE tool allows users to (1) add projects to dataset, (2) read, (3) update and (4) delete projects.<br>
Important notes for project creation:<br>
* Users must provide URL to GitHub repository containing '....../tree/commit'. The tool will process the project and provide instances (functions/classes) to be annotated.
* Users can specify the folders to be ignored by the tool. Instances from the specified folder will not be processed.
* Users can specify the percentage or number of instances to be processed by the tool (default setting is 100% percentage).
* Users can set the metric filters to filter the instances that the tool will process. The tool provides the list of metrics for each code smell chosen when creating the dataset (see _Dataset CRUD_). User sets MIN and/or MAX values for chosen metrics. The tool will process instances that satisfy the given filters. For example, the user does not want to annotate instances shorter than 10 lines of code, so he can specify a filter where the MIN value for the number of lines of code is set to 10.
* After the project is processed, the user will see the instances to be annotated for each code smell

5. [Annotation](https://1drv.ms/u/s!ApFRm5XMF8KXhMkxNedAxXZPUhO5qA?e=NkzNES) - DSE tool allows annotators to (1) annotate instances, (2) update annotations, (3) search and filter instances. Important steps for annotating instances:<br>
* Annotator can analyze instance by looking at the source code, structural metrics, relationships graph and related instances.
* Annotator fills the annotation form by selecting applicable heuristics, that were previously defined in the annotation schema (see _Annotation Schema CRUD_). Annotator can provide the reason for each applicable heuristic. Annotator can leave a note. Annotator chooses severity, that was previously defined in the annotation schema (see _Annotation Schema CRUD_). 


***

Determining dataset instances that require further annotations (e.g., those annotated by a single annotator or where there is no consensus for the final label).
During annotation, it is possible to filter instances that do not have enough annotations, as well as instances that have disagreeing annotations. During the review of disagreeing annotations, it is possible to see the completed annotation forms of all annotators, and after the discussion of the annotators, the annotations should be changed so that the annotators agree.

Calculating annotation consistency regarding code metrics for one or multiple annotators.
For each project in the dataset, it is possible to check the consistency of the annotations:
- Calculating consistency for one annotator
- Calculating code metrics significance for a single annotator
- Calculating consistency between annotators
- Calculating code metrics significance between annotators

Exporting an annotated dataset to excel files.
At any moment, it is possible to export a dataset, whereby all information related to existing annotations will be saved in an excel file.