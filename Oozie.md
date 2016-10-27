[Oozie Workflow Overview] (http://oozie.apache.org/docs/4.2.0/DG_Overview.html)

- Server based workflow engine running workflow jobs with actions that run Hadoop Map/Reduce and Pig jobs.
- Oozie is a Java Web-Applicatino that runs in a Java servlet-container.
- A workflow is a collection of actions (Hadoop Map/Reduce jobs, pig jobs) arranged in a control Direct Acyclic Graph. "Control dependency" from one action to another means that the second action can't run until the first action has completed.
- Definitions written in hPDL (XML Process Definition)
- Workflow actions start jobs in remote systems (Hadoop, Pig). Upon action completion, the remote systems callback Oozie to notify the action completion, at this point Oozie proceeds to the next action in the workflow.
- Workflows contain control flow nodes and action nodes.
1. Control Flow nodes: define the beginning and the end of a workflow(start, end and fail nodes) and provide a mechanism to control the workflow execution path (decision, fork, and join nodes)
2. Action nodes are the mechanism by which a workflow triggers the execution of a computation/processing task. Oozie provides support for different types of action: Hadoop map-reduce, Hadoop file system, Pig, SSH, HTTP, email and Oozie sub-workflow. Can be extended to support additional types.
3. Can be parameterized using variables like ${inputDir}.  When submitting a workflow job values for parameters must be provided. If properly paramterized (different output directories) several identical workflow jobs can run concurrently.



