# What google classroom provides:
### As a teacher: 
* I can create a Class
    1. Class Name
    2. Section
    3. Subject
    4. Room

### On the teacher's dashboard:
* I see all my classrooms
* I am able to select a classroom and view the classroom code

### On the Student's dashboard:
* I am able to join a classroom with classroom code

### On the teacher's dashboard:
* On viewing a particular classroom, I can see all students in that classroom
* Inside a classroom I can create an assignment with the following attributes and assign the assignment: 
    1. Question
    2. Description
    3. Due Date
    4. Topic
    5. Multiple Attachments (Attachment can be shared as view only or Editable by students or Make a copy for each student)
* Teacher can either immediately Assign the assignment or Save a Draft or Schedule the assignment

### On the Student's dashboard:
* I see a stream tab showing me the latest activity by teacher
    eg: Teacher assigned an assignment
        Teacher commented
* I see a classmates tab showing me all my classmates
* I can solve the assignment the teacher assigned and turn it on or save for later

### On the teacher's dashboard:
* When inside a classroom and assignment, I am able to view all submissions from students and a count of DONE vs NOT DONE
* I can evaluate a students assignment and give marks to it. And then mark the assignment DONE
* I can return the work to a student by adding any comments 

### On the Student's dashboard:
* In the stream tab, I see when the teacher has evaluated my assignment and the marks I have scored
* In the stream tab, I see all comments that the teacher has returned to me

### My learning from the past edu project launched in India:

2 most important features that proved the USP are:
* Ability for teacher to draft / schedule an assignment
* Notification's / Feed / Stream tab for children (From my experience, the key problem this solved is children did not need to remember what they need to exactly look for. All latest updates were made available in this section making the child aware may it be a new assignment, an evaluation or more)

### NodeJs api client:
https://github.com/googleapis/google-api-nodejs-client#google-apis-nodejs-client

# Google Classrooms api analysis
### Create course:
function createCourse() {
  var course = {
    name: '10th Grade Biology',
    section: 'Period 2',
    descriptionHeading: 'Welcome to 10th Grade Biology',
    description: "We'll be learning about about the structure of living creatures from a combination of textbooks, guest lectures, and lab work. Expect to be excited!",
    room: '301',
    ownerId: 'me',
    courseState: 'PROVISIONED'
  };
  var course = Classroom.Courses.create(course);
  Logger.log('Course created: %s (%s)', course.name, course.id)
}

### Add teacher to cource:
String courseId = "123456";
String teacherEmail = "alice@example.edu";
Teacher teacher = new Teacher().setUserId(teacherEmail);
try {
    teacher = service.courses().teachers().create(courseId, teacher).execute();
    System.out.printf("User '%s' was added as a teacher to the course with ID '%s'.\n",
            teacher.getProfile().getName().getFullName(), courseId);
} catch (GoogleJsonResponseException e) {
    GoogleJsonError error = e.getDetails();
    if (error.getCode() == 409) {
        System.out.printf("User '%s' is already a member of this course.\n", teacherEmail);
    } else {
        throw e;
    }
}

### Enroll student to course:
String courseId = "123456";
String enrollmentCode = "abcdef";
Student student = new Student().setUserId("me");
try {
    student = service.courses().students().create(courseId, student)
            .setEnrollmentCode(enrollmentCode)
            .execute();
    System.out.printf("User '%s' was enrolled as a student in the course with ID '%s'.\n",
            student.getProfile().getName().getFullName(), courseId);
} catch (GoogleJsonResponseException e) {
    GoogleJsonError error = e.getDetails();
    if (error.getCode() == 409) {
        System.out.println("You are already a member of this course.");
    } else {
        throw e;
    }
}

### Create assignments:
courseWork = {
  'title': 'Ant colonies',
  'description': 'Read the article about ant colonies and complete the quiz.',
  'materials': [
     {'link': { 'url': 'http://example.com/ant-colonies' }},
     {'link': { 'url': 'http://example.com/ant-quiz' }}
],
  'workType': 'ASSIGNMENT',
  'state': 'PUBLISHED',
}
courseWork = service.courses().courseWork().create(
    courseId='<course ID or alias>', body=courseWork).execute()
print('Assignment created with ID {0}'.format(courseWork.get('id')))

### Manage Topics:
topic = {
    "name": 'Example Topic'
}
response = service.courses().topics().create(
  courseId=<course ID or alias>,
  body=topic).execute()
print('Topic created: ', response['name'])

### Receiving Push notifications:
https://developers.google.com/classroom/guides/push-notifications#topic-setup

# Challenges with Setting up a Pub Sub framework:
### Architecting this would be complex as we would have to keep information of what notifications have been consumed and what haven't been
### Horizontal scaling of our backend would bring in another set of complexity because now the notifications cannot be received directly by the server, but another application which in turn invokes one server


# First thoughts on suggested approach:

1. Create Classroom
	{
		Subject
		Room
		Notes
		Teacher Info
		Class Name
	}

2. Link ClassRoom to Students
	{
		ClassroomId
		StudentId
	}

3. Create assignment inside classroom
	{
		ClassroomId
		AssignmentId
		Assignment name
		Assignment attachments [
			Assignment pebl details...,
		        Assignment Links
		]
		Question
		Created dat time
		Description
		Due Date
		Topic
		Share / Schedule / Draft
	}

4. Student submission 
{
	ClassroomId
	AssignmentId
	StudentId
	Question
	Description
	Answer
	Marks
	Comments
        IsSubmitted
        IsLocked
	IsCorrected
}


