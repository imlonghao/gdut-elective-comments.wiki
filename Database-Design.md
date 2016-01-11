### courses

- ObjectId
- TeacherName
- Name
- Type
- Campus
- Academy
- isPub

### tags

- ObjectId
- CourseId -> courses.ObjectId
- Name
- StudentId
- Time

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
- CheckIn
- FinalTestType
- Mark
- Time

### logs

- TODO