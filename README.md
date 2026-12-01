# Routine Generator

A JavaFX desktop application that builds a Sunday–Thursday class timetable from teacher availability and the number of classes each subject needs per week.

[<img src="docs/visuals/timetable.png" width="600" alt="Generated five-day timetable for Algorithms and Databases">](docs/visuals/timetable.png)

*In this local run, the scheduler placed four Algorithms classes and three Databases classes across ten available timetable slots. Empty slots appear as “None”.*

[Watch the 12-second walkthrough](docs/visuals/walkthrough.gif) · [View teacher availability](docs/visuals/availability.png) · [View an infeasible result](docs/visuals/no-solution.png)

**Team attribution.** The team developed this academic project locally and demonstrated it to its university instructor. A teammate, [shohag-shadow](https://github.com/shohag-shadow), uploaded the [original repository](https://github.com/shohag-shadow/Routine-generator).

## How a week is built

1. Set the institution, periods per day, teacher count and subject count. [Setup screen](docs/visuals/setup.png)
2. Mark the periods when each teacher is available. Choose a teacher and a weekly class count for each subject. [Subject form](docs/visuals/subject.png)
3. Generate the timetable. In a second local run, a subject needed six classes over five days. The one-class-per-subject-per-day rule made that request infeasible, and the application displayed its failure screen.

## Inside the scheduler

The solver visits slots in day-and-hour order. A subject is eligible when its teacher is available, its weekly quota is still open, it has not been scheduled that day, and the slot is empty. The solver tentatively assigns it and searches the next hour. If that branch fails, it restores availability, the subject count and the slot before trying another subject. It leaves a slot empty when no subject is eligible. [Scheduling algorithm](RoutineGenerator/src/main/java/com/mycompany/routinegenerator/Routine.java)

<details>
<summary>Follow the backtracking decisions</summary>

![Decision flow for reserving a period, testing the weekly quota and undoing unsuccessful assignments](docs/visuals/backtracking.png)

</details>

![JavaFX forms populate the in-memory Routine object, which produces either a timetable or the failure screen](docs/visuals/architecture.png)

Teacher availability, subject quotas and the timetable live in arrays for the current run. The application uses no database. [FXML screens](RoutineGenerator/src/main/resources/com/mycompany/routinegenerator) · [Controllers and solver](RoutineGenerator/src/main/java/com/mycompany/routinegenerator)

## Run locally

Open the `RoutineGenerator` folder as a Maven project in Apache NetBeans and choose **Run**. From the same folder, the Maven equivalent is `mvn javafx:run`. The captures use the repository's Java source, FXML and declared JavaFX 13 dependencies, with JDK 21. [Build configuration](RoutineGenerator/pom.xml)
