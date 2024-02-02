The DataSet Explorer console application should allow the user to quickly and easily use all the features provided by the module. The console application has four main functionalities that match the use cases of the module, and these are available in the main menu (shown in the figure below):

[[/images/de-console-app/main_menu.PNG]]

Suppose a user chooses to create a dataset. In that case, it is necessary to enter the data set name, the path to the folder where the generated dataset will be saved and the path to the file containing projects information (.csv file containing data for one or more projects in the form of (A) project name and (B) project URL on Github). The following illustrations show this use case and an example of a .csv projects file.

[[/images/de-console-app/input_create_dataset.PNG]]
[[/images/de-console-app/create_dataset_projects.PNG]]

For the second use case (dataset analysis), the user should enter the path to the file containing projects information (.csv file containing data for one or more projects in the form of (A) the path of the folder where the annotated dataset is located and (B) the path to the folder where the analysis results will be saved). The user can choose one of two options - finding instances that require additional annotation or instances with all disagreeing annotations. This use case and .csv projects file are shown in the figure below.

[[/images/de-console-app/input_analysis_dataset.PNG]]
[[/images/de-console-app/analysis_dataset_projects.PNG]]

Regarding the third use case, the user should specify the paths to the .csv files with projects and annotators' information and the path to the folder where the dataset will be exported. Examples of these files are shown below. For projects, it is necessary to specify (A) the path to the local repository and (B) the path to the folder with annotations for a given project. For annotators, it is necessary to provide (A) id, (B) years of experience, and (C) ranking.

[[/images/de-console-app/input_export.PNG]]
[[/images/de-console-app/export_dataset_projects.PNG]]

[[/images/de-console-app/export_dataset_annotators.PNG]]

For the fourth use case, the user enters the paths to the .csv files with projects and annotators (as in the third use case). After selecting one of the four offered options, the user should also enter the id of the specific annotator or the severity value to perform the analysis.

[[/images/de-console-app/input_consistency.PNG]]

