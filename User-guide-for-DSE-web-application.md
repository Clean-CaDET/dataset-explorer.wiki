The DataSet Explorer web application should allow a group of annotators to quickly and easily use the following functionalities:
1. Building an annotation-ready dataset.
The user creates an empty dataset, specifying the name and the code smells that will be annotated within this set. 
![image](https://user-images.githubusercontent.com/15254876/207842516-e2133968-b795-44db-aae7-62ec5b02cf12.png)

Multiple projects can be added within one dataset, providing a link to the Github repository. It is possible to set filters that will limit the number and type of instances that will be in the project.
![image](https://user-images.githubusercontent.com/15254876/207842689-dbb0079a-bba7-41b7-9d49-c967d3b41b56.png)

2. Analysis of instances that need to be annotated
For each instance from the project, it is possible to analyze several aspects, such as the source code, the related instances and the relationship graph.
![image](https://user-images.githubusercontent.com/15254876/207843222-9a613e66-75dd-4d15-ba80-bffbccb47147.png)
![image](https://user-images.githubusercontent.com/15254876/207843412-de0de374-d659-4428-bd3b-fe3ea6240b60.png)
![image](https://user-images.githubusercontent.com/15254876/207843483-dee3b09e-f86e-4c13-954a-56aee9796e48.png)

3. Simultaneous annotation of instances by a group of annotators
During annotation, the annotator fills in the annotation form.

![image](https://user-images.githubusercontent.com/15254876/207843926-120d96e6-b96b-4ce1-9afb-633d7ff5ee72.png)

4. Determining dataset instances that require further annotations (e.g., those annotated by a single annotator or where there is no consensus for the final label).
During annotation, it is possible to filter instances that do not have enough annotations, as well as instances that have disagreeing annotations. During the review of disagreeing annotations, it is possible to see the completed annotation forms of all annotators, and after the discussion of the annotators, the annotations should be changed so that the annotators agree.

5. Calculating annotation consistency regarding code metrics for one or multiple annotators.
For each project in the dataset, it is possible to check the consistency of the annotations:
- Calculating consistency for one annotator
- Calculating code metrics significance for a single annotator
- Calculating consistency between annotators
- Calculating code metrics significance between annotators

6. Exporting an annotated dataset to excel files.
At any moment, it is possible to export a dataset, whereby all information related to existing annotations will be saved in an excel file.

7. Defining annotation scheme
Annotators can modify the annotation scheme by adding new code smells, heuristics and severities that can be assigned during annotation.
![image](https://user-images.githubusercontent.com/15254876/207845187-8176fef6-a3a9-4375-bd0f-8e5642d6f13e.png)