Introduction: 

Team Members

Shainah 	Kalicharan			816030327
Luke		Lutchman			816031892
Joshua 		Valentine Williams		816029885
Dillan		Parmanan			816032956
Adrienne	Baptiste			816020784
Lee 		La Hee				816029938




Project scope

The Automated Judge System is an application that streamlines the marking of  Assignment 1 OOP I by automating the process. The application handles an assignment submission in a zip file, extracting all the assignment files. Various tests are then run on each class in the assignment, with each test being based on a requirement in the marking rubric. These check for the class’ declaration, attribute declarations, method declarations, and assert that these methods give the correct output when run . Passing each test grants the respective amount of marks that it's worth and the student’s score is tallied. The degree of failure is also taken into account in giving marks, and constructive feedback is given on how the student went wrong. All this information is then summarized into a pdf file, and zipped with the rest of the student’s original files.

To ensure the efficient functioning of the system, some constraints will be put in place. The system will exclusively accept zipped files containing Java program files. Any other file format will be rejected and generate an error message as feedback. Furthermore, the system will evaluate submissions based on the marking rubric only, any additional features will not be accommodated. Moreover, the feedback feature of the system will not perform code-level debugging assistance.






Purpose


Marking hundreds of assignments manually is a very tedious, time consuming and arduous task.

Assignments results often come out very slowly, due to the sheer number of assignments that need to be graded.

Marking assignments manually is susceptible to human error, especially for that many assignments.

Marking that many assignments may lead to inconsistencies, especially in cases where there are more than one marker.

There is a lack of efficient structured feedback, where you get a score but you cannot pinpoint why you lost marks.

There is a lack of adherence to submission format by students, causing additional preparation of the submission files, in order for them to be marked.
















Analysis: 

Major requirements and use cases

The application shall allow a user to input a student’s assignment in a zipped file.

The application shall be able to zip and unzip files.

The application shall be able to read the assignment code.

The application shall be able to run test cases to evaluate the performance of the student’s code.

The application shall be able to calculate a score based on how well each test case was completed.

The application shall be able to give feedback on how incorrect code could be fixed.

The application shall be able to generate a PDF report on the code, feedback for each test case, and the assignment score.

The application shall allow a user to receive the PDF report in the original student assignment zip file.

The application should mark an assignment from start to finish and generate a report within 3 seconds.

The PDF report should be presented in a well organized format with clear and descriptive language, to allow for the easy interpretation of feedback.




Target students

The target students for the Automated Judge System are students enrolled in the Object Oriented Programming 1 course in U.W.I.


Design: 

Design patterns used
Due to certain difficulties, we were not able to implement three design patterns. However, we shall explain the ways in which we intended to implement them.


Observer Design Pattern

There would be an observer interface called Observer. This will contain the update method that accepts a string in its parameter.

There would then be a concrete observer, MarkAssignments which implements the interface. This will override the update method , which will write the information sent to the text file.(The text file is later converted to a PDF)

There would be a subject interface called ClassTester which has the addObserver, removeObserver, and notifyObserver methods

There would then be concrete subjects which would be each test class. These will include PassengerTester, FlightTester, LuggageManifestTester, LuggageSlipTester. I will explain PassengerTester but that same applies for all the testers. The PassengerTester will implement the ClassTester interface. There must be a collection of observers in the class as well. The addObserver and removeObserver method must be overridden, allowing you to add an observer or remove an observer from the collection respectively. The notifyObserver method would also be overridden in order to call the update method of each of the observers in its collection. 

The concrete subjects must all add the concrete observer, MarkAssignment using the addObserver method. The concrete subjects, like PassengerTester, will then run the tests for the PPassenger class (in this example)  and compile the results into a string (each would test the class they are responsible for). The notifyObservers method is called with this string, which then calls the update method of the MarkAssignment class. This then causes the result to be written to the text file. 

Implementing this design pattern grants the benefits of  supporting loose coupling between objects and granting the ability to send data to another object efficiently without changes to either class.




Strategy Design Pattern

This can be applied in expanding from only marking assignment 1, to marking assignment 1, 2 and 3.

There will be a strategy interface named Strategy. This will have the markAssignment method.

There will be concrete strategies MarkAssignment1, MarkAssignment2 and MarkAssignment3 which will implement the Strategy interface. The concrete strategies will have a zipPath attribute and will have a constructor, with a String parameter to set the path of zip. The markAssignment method must be overridden. An example is MarkAssignment1 which will have the way to mark assignment 1 (everything from the main of the actual MarkAssignment class in our code)  inside the markAssignment method. Since it has the path to the zip file, it can get to the assignment, run the tests and create the PDF. 

A new main class App.java will be created. In the main method of this class, there can be a collection of the Strategy interfaces named checkers:

checkers.add( new MarkAssignment1(“path to zip” ) ); //give path for assignment 1 zip
checkers.add( new MarkAssignment2( “path to zip”) ); //give path for assignment 2 zip
checkers.add( new MarkAssignment3( “path to zip”) ); //give path for assignment 3 zip

for(Strategy checker: checkers)
checker.markAssignment ();



Implementing this design pattern will grant the benefit of promoting polymorphism. This means that the objects can be swapped at runtime. This also makes the code more extensible ( eg. by adding on another concrete strategy ), and still adhering to the open/closed principle.








Facade Design Pattern

Altering the code in the way above would also implement the facade design pattern. This is so, because all the concrete Strategies behave like a facade, a unified higher level interface to a subsystem that makes it easier to use. 

A client would only have to call the markAssignment method of the concrete Strategy, which handles the subsystems that are used in marking the assignment.

For example, in the MarkAssignment1 class, the markAssignment method would coordinate the operation of the subsystems ClassCopier, TxtFileToPDF, UnzipFiles, WrtiteToText, and ZipFiles.

Implementing this design pattern reduces the number of objects that the client deals with making the subsystem easier to use. It also promotes loose coupling between classes.







Conformance to SOLID

Our project certainly demonstrated a high level of adherence to the SOLID principles of design.

Single Responsibility Principle (SRP)

Single responsibility states that a class should have only one reason to change, meaning it should have only one responsibility or job.

We can see this shown in classes having their own singular purpose like ZipFile, whose only purpose is to zip files, WriteToText, whose only purpose is to write to a text file, or even TxtFileToPDF whose only purpose is to convert a text file to a pdf.    




The ‘WriteToText’ class has a single responsibility: handling file writing operations. It encapsulates methods for writing content to a text file.

      The ‘TxtFileToPDF’ class has a single responsibility: converting a txt file to a PDF. It encapsulates methods for creating a PDF file.


Open/Closed Principle (OCP)

The open/closed principle states that software entities should be open for extension but closed for modification.

We can see this with the WriteToText class which can be extended without modifying the existing methods.


The ‘WriteToText’ class can be extended to support additional file formats or features without modifying the existing file writing methods


Liskov Substitution Principle (LSP)

The Liskov Substitution Principle states that objects of a superclass should be replaceable with objects of a subclass without affecting the correctness of the program.

Throughout the process of developing the Automated Judge System, the Liskov Substitution Principle was not violated due to the fact that the inheritance relationships between classes were not implemented.
     


Interface Segregation Principle

The interface segregation principle states that a class should not be forced to implement interfaces it does not use.

We can observe that there are no examples of classes in the project being forced into implementing interfaces that they do not use.

Dependency Inversion Principle

The dependency inversion principle states that high-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details. Details should depend on abstractions. A rule to note is that if you apply the Open/Closed Principle and the Liskov Substitution Principle to your code, it will also follow the Dependency Inversion Principle.

It can be seen that the high level module WriteToText adheres to the Open/Closed principle, and that there was no violation of Liskov Substitution Principle. This would mean that the WriteToText class inherently conforms to the Dependency Inversion Principle.

  




















Class Diagram



















Implementation: 

How to run

The user must place the zip file into the main folder of the application
The user must then enter the name(or path?) of the zip file into the main page
The user must then run the program and the assignment is marked and the PDF is created 
The user can then use the changed zip file to return to the student as their marked assignment


Setup requirements

The student must name their zip file in the correct format  outlined in the assignment instructions.
The student must not have the assignment files in a folder in the zip folder.
The student must correctly name their files, according to the assignment instructions .

API DOCUMENTATION

JavaDoc created in the code. To run, click go live on vscode, go into the target folder,then into the site folder, then into APIdocs folder. The documentation will open automatically.



![image](https://github.com/joshuamvw/team3/assets/98187485/3dabf858-b74c-49b5-9de4-283ddb7324fd)
![image](https://github.com/joshuamvw/team3/assets/98187485/afdcc922-64b0-44f3-b52d-b5f23cbb1a7a)
![image](https://github.com/joshuamvw/team3/assets/98187485/a01a7293-3f41-488c-a5dd-93a2daaa029c)
![image](https://github.com/joshuamvw/team3/assets/98187485/2a1a84e3-43e2-47eb-b275-eb5cd3a8d6b8)
![image](https://github.com/joshuamvw/team3/assets/98187485/a2df47e0-2d70-44f9-bfb9-9628be0fdfa1)
![image](https://github.com/joshuamvw/team3/assets/98187485/fcc06b1c-9898-48f6-9522-81a99b65b1ee)
![image](https://github.com/joshuamvw/team3/assets/98187485/8814ab45-e232-4c22-bfcf-8881c94d9aed)
![image](https://github.com/joshuamvw/team3/assets/98187485/d3b166e0-b85b-4bbd-97a2-cb730b8b4f8a)
![image](https://github.com/joshuamvw/team3/assets/98187485/90e51b6d-ceda-4368-b923-fefc2612a7ff)



Demo video link

https://www.youtube.com/watch?v=pnsnnPmKABA
