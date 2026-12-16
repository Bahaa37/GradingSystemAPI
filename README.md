# GradingSystemAPI

A small REST API for a student grading system, written in 2023 to practice ASP.NET Core Web API with Dapper. It reads students and their subject scores from SQL Server and turns the scores into letter grades.

## Endpoints

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/student/GetAll` | Every student, each with their subjects and overall grade |
| GET | `/api/student/GetStudent/{Id}` | One student with their subjects and overall grade |
| POST | `/api/student/AddStudent` | Add a student. Query: `Name`, `NationalId`, `AcademicYear` |
| POST | `/api/student/EditStudent/{Id}` | Update a student. Query: `Name`, `NationalId`, `AcademicYear` |
| POST | `/api/grade/EditGrade/{StudentId}/{SubjectId}` | Set both semester scores for one subject. Query: `Semester1`, `Semester2` |

All data access goes through stored procedures (`dbo.AddStudent`, `dbo.EditStudent`, `dbo.GetStudentsSubjects`, `dbo.EditStudentGrades`) on a `student` table.

## Grades

A subject's score is the sum of its two semester marks. The letter grade depends on that score as a percentage of the subject's maximum: A from 90%, B from 75%, C from 65%, D from 50%, and F below. The overall grade applies the same thresholds to the total score against the total maximum.

## Running it

1. A local SQL Server instance with a `GradingSystem` database. `appsettings.json` connects with Windows authentication to `Data Source=.`. The database scripts are not in this repository.
2. `dotnet run`, then open `/swagger` in a browser. Swagger is only served in the Development environment.

CORS allows any origin so that [GradingSystem-Angular](https://github.com/Bahaa37/GradingSystem-Angular) can call the API while both run locally.
