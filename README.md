
research-data：

1 ebompbom.json (Engineering and Production Bill of Materials):
Contains the hierarchical structure of components, including assembly relationships, material specifications, and detailed part lists required for each component.

2 componentProductionPlan.json (Component Production Requirements):
Defines the target production goals, including component categories, quantities, priorities, and strict deadlines (Required Completion/Arrive Dates) for the scheduling horizon.

3 cuttingScheme.json (Nesting and Cutting Patterns):
Details the material utilization strategy, specifying how individual parts are nested within raw plates, including cutting lengths and the specific parts sharing a single raw material sheet.

4 cuttingPlan.json (Raw Material Processing Schedule):
Specifies the initial timeline and production line assignments for the cutting phase, which serves as the foundation for the subsequent component production.

5 productLineMassage.json (Production Line Capabilities):
Describes the technical attributes of each production line, such as processing efficiency, labor configuration (job types), and the specific manufacturing processes each line can handle.

6 scheduleDate.json (Operational Time Constraints):
Sets the global scheduling start time and the daily available working hours for different production lines.

7 scheduleProcess.json (Process Sequence and Routing):
Outlines the sequential manufacturing steps (e.g., welding, correction, milling) for each component, including their estimated durations and line assignments.

8 schemePreprocess.json (Preprocessing Logic for Nesting):
Maps the relationship between specific components and their corresponding cutting schemes, facilitating the algorithm's ability to handle parts sharing.

9 cuttingProcessNumber.json (Process Identification):
A configuration file defining the unique identifiers for cutting-related operations within the system.

10 progressInformation.json (Real-time Status Tracking):
Records the current completion status of various production tasks, allowing the algorithm to account for work-in-progress (WIP) during dynamic scheduling.
