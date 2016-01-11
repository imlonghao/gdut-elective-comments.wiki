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
- CheckIn
- FinalTestType
- Mark
- Time

### logs

- TODO