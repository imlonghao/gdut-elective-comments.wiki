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
- Content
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