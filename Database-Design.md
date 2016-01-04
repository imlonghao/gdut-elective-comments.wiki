### courses

- ObjectId
- TeacherId -> teachers.ObjectId
- Name
- Type
- Campus
- Academy

### tag

- ObjectId
- CourseId -> courses.ObjectId
- Name
- StudentId
- Time

### teachers

- ObjectId
- Name
- Sex
- Phone
- Email
- Academy
- Department
- Background
- Bachelor
- Title
- Direction

### comments

- ObjectId
- CourseId -> courses.ObjectId
- StudentId
- NickName
- Content
- Time

### evaluations

- ObjectId
- CourseId -> courses.Id
- StudentId
- NickName
- CheckIn
- FinalTestType
- Mark
- Time

### logs

- ::TODO