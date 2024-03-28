In this section, we will present the DataSet Explorer functionalities. We will describe the most important functionalities and present activity diagrams to provide a better understanding of these functionalities. We will also provide videos demonstrating the functionalities.<br>
<br>
Secondly, we present class diagrams showing entities and their relationships. By understanding these entities and their relationships, users and developers can better customize DataSet Explorer to fit their needs and integrate it with other software or systems.

Functionalities are divided into the following sections:
1. Annotation schema
2. New dataset
3. Annotated dataset

## 1. Annotation schema
### 1.1 CRUD (create, read, update, delete)
DSE tool allows users to define annotation schema by creating code smells, heuristics for each code smell, and severities for each code smell. Users can create any number of code smells, heuristics, and severities. They can also read, update, and delete annotation schema entities (code smells, heuristics, and severities). An activity diagram of CREATE functionality can be seen below:
<div align="center">
<img src="https://github.com/Clean-CaDET/dataset-explorer/assets/15254876/6de48ae6-3ca5-41c4-8566-c3c4a990ad45" width="600px">
</div>

Annotation schema entities and their relationships can be examined in the class diagram below:<br>
<div align="center">
<br>
<img src="https://github.com/Clean-CaDET/dataset-explorer/assets/15254876/d9104498-183a-4997-b8eb-078099e7208a" width="350px"><br>
</div>

Watch a [video](https://youtu.be/SDvz0ctul8M) demonstrating these functionalities.

### 1.2 Search and filter
The DSE tool allows users to search code smells and heuristics based on names. Users can also search severities based on values. Next, users can filter code smells by code snippet type.

Watch a [video](https://youtu.be/aBDZyxvQmz0) demonstrating these functionalities.

## 2. New dataset
### 2.1 CRUD (create, read, update, delete)
The DSE tool allows users to create, read, update, and delete datasets. After creating an empty dataset, the tool allows users to add projects to the dataset*. Users can also read, update, and delete projects within the dataset. Below is an activity diagram of CREATE functionalities:
<div align="center">
<img src="https://github.com/Clean-CaDET/dataset-explorer/assets/15254876/f4b3beb5-177f-43ed-b056-85ed176c8bdb" width="500px">
</div>
Dataset entities and their relationships can be examined in the class diagram below:<br><br>
<div align="center">
<img src="https://github.com/Clean-CaDET/dataset-explorer/assets/15254876/61c20b43-2206-4c80-9fbd-6add40bee2a3" width="600px">
</div>
Since the dataset can contain several code smells, the tool will divide the instances within the project into several groups - a group for each code smell selected for the dataset. This group is represented by the SmellCandidateInstances class. Example: The user created a dataset for two code smells - Long Method and Large Class. The user adds projects to the dataset. The tool creates two groups (one group for Long Method and one group for Large Class code smell) and assigns instances to these groups:
<div align="center">
<img src="https://github.com/Clean-CaDET/dataset-explorer/assets/15254876/bb97cd1c-8657-4850-a642-642b5372fe60" width="1000px">
</div>

_*Adding projects to a dataset: Users must provide a URL to the GitHub repository containing '....../tree/commit'. The tool will process the project and provide instances (functions/classes) to be annotated. Users can specify the folders to be ignored by the tool. Instances from the specified folder will not be processed. Users can specify the percentage or number of instances to be processed by the tool (default setting is 100% percentage). Users can set the metric filters to filter the instances that the tool will process. The tool provides the list of metrics for each code smell chosen when creating the dataset. The user sets MIN and (or) MAX values for chosen metrics. The tool will process instances that satisfy the given filters. For example, the user does not want to annotate instances shorter than 10 lines of code, so he can specify a filter where the MIN value for the number of lines of code is set to 10._

Watch a [video](https://youtu.be/FKn39jlk_Ak) demonstrating the dataset functionalities, and a [video](https://youtu.be/TVb9BjpGQl4) demonstrating the project functionalities.<br>

### 2.2 Search and filter
DSE tool allows users to search datasets, projects, and instances. It also allows users to filter instances based on group. For example, the user created a dataset for two code smells: Long Method and Large Class. The tool created two groups (a group for Long Method and a group for Large Class code smell) and assigned instances to them. Filtering by group will display only instances that belong to that group.<br>
Watch a [video](https://youtu.be/oCX9_pJDebY) demonstrating these functionalities.

## 3. Annotated dataset
### 3.1 CRU (create, read, update)
DSE tool allows users to annotate datasets. The user chooses the project within the dataset, the group within the project, and the instance within the group. The user analyzes the instance and fills in the annotation form. Users can also read and update previously created annotations. An activity diagram of this functionality (annotating instances) can be seen below:
<div align="center">
<img src="https://github.com/Clean-CaDET/dataset-explorer/assets/15254876/adf09a13-81a3-448d-ae9d-f9f0a00fb62b" width="600px">
</div>
Annotation related entities and their relationships can be examined in the class diagram below:<br><br>
<div align="center">
<img src="https://github.com/Clean-CaDET/dataset-explorer/assets/15254876/41bd8c84-1284-4170-9e0d-9a3c87c478f2" width="600px">
</div>

Watch a [video](https://youtu.be/Eg7fXzzLoUs) demonstrating the annotation functionalities.

### 3.2 Automatic annotation
DSE tool allows users to automate the annotation process by switching to "Automatic annotation mode". When this mode is enabled, the DSE tool automatically switches the user to the next instance after the user annotates an instance.<br><br>
Watch a [video](https://youtu.be/uXYXfPGrzRQ) demonstrating this functionality.

### 3.3 Search and filter
DSE tool allows users to filter annotated instances. The user can filter instances based on several filters:
- whether instances are annotated or not
- what severity was assigned
- whether the user left the note or not

Watch a [video]() demonstrating these functionalities. // TO DO

### 3.4 Analysis of annotated dataset
DSE tool allows users to determine instances requiring further annotation. These include:
- instances without any annotations
- instances annotated by a single user
- instances annotated by multiple users, but their annotations are in conflict, and there is no consensus among them

DSE tool allows users to determine fully annotated instances (all annotators annotated the instance) with disagreeing annotations. For such instances, users can see the completed annotation forms of other users. After the users have discussed the instance, the annotations should be changed to make a consensus.

Watch a [video](https://youtu.be/4LJyaqBpK1w) demonstrating these functionalities.

### 3.5 Exporting dataset
The dataset can be exported in several ways:<br>

1. The user can export their annotations (draft dataset) at any time, regardless of whether he has annotated all instances. Watch a [video](https://youtu.be/MbtZHn1EGQs) demonstrating this functionality.<br>The draft dataset is exported as a .xlsx file. An example of the exported draft dataset can be found [here](https://youtu.be/MsbZMYnvwOE).

2. The user can export a completely annotated dataset. The complete dataset contains annotations from all users. The exportation is based on draft datasets previously exported by each user, so it is necessary to specify the path to the text file containing a list of those draft datasets. Check the example of such a file [here](https://youtu.be/pJTZhnfuAHY). The exported complete dataset contains the following:
- Annotation files containing annotations of all users for each instance, and the final annotation obtained using the majority vote algorithm
- Heuristics files containing heuristics marked as applicable by each user for each instance
- Metrics files containing values of structural metrics for each instance

Check the example of exported dataset [here](https://youtu.be/3r7hvsShX0s).<br>
Watch a [video](https://youtu.be/Zw83-Tctxbo) demonstrating this functionality.