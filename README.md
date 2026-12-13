# Jonathan Wanagel CS-499 ePortfolio
## Professional Self-Assessment
As an experienced software engineering professional, the computer science program at SNHU has helped me strengthen my breadth and depth of skills.  Some example areas of new technical knowledge include hands-on experience with machine learning in CS-370, mobile application development in CS-360, 3D graphics in CS-330, and NoSQL databases in CS-465.  

The program also enabled me to build on my mathematics knowledge with classes on Discrete Mathematics and Applied Linear Algebra.  Across many classes I was able to further develop my written communication skills through numerous writing assignments.

Overall, the program coursework and developing this ePortfolio help showcase my strengths in building complex full-stack software applications that are secure and high quality.  My professional goal of being a highly technical engineering manager was further shaped through the technical training on current technologies.  My professional value of creating outstanding software products is supported by the program having a focus on high-quality engineering.  Keeping up technical skills even in management roles is important for ongoing employability in the tech industry.

The program taught skills in using GitHub, Agile methodologies, and properly structuring and commenting code for better collaborating in a team environment, for example from CS-250 covering the Software Development Lifecycle.  There were class assignments that helped build stakeholder communication skills by writing documents for a simulated customer, such as class CS-465 which required writing a software design document for Travlr Getaways.  My class projects and this ePortfolio project required developing appropriate data structures and algorithms to efficiently solve problems, using good software engineering practices, and utilizing different database technologies, with examples being CS-300 on Data Structure and Algorithm analysis and design.  Software security was emphasized including class CS-305 on software security and incorporating security best practices into my ePortfolio project.

## Portfolio Artifacts
My portfolio artifacts represent three enhancements made to the full-stack mobile application I created in CS-360.  It is a weight-tracking application which allows a user to track their weight goal and progress made over time.  The three enhancements demonstrate an ability to make improvements in software engineering and design, data structures and algorithms, and databases.

The enhancements made include creating a Windows version of the application using C# and WPF instead of Java, adding analytics reporting capability using an efficient algorithm with O(n) time complexity, and migrating the database from SQLite to MongoDB.  The enhancements also make the application better structured, with more code comments, and improved security.  Collectively these enhancements demonstrate a broad range of computer science abilities necessary for creating complete solutions.

## Code Review
The capstone project started with doing a code review of the original artifact files.

[Informal code review of original artifacts](https://1drv.ms/v/c/839a83f445f63ff9/IQA2Xzh5ERCIR4nIQHCUIN51AZkgjI7UsR-ggfDgdlCqv5Q?e=V2FLH8)

## Original Artifact
The original artifact is a weight tracking application for an Android device that I created in my CS-360 Mobile Architecture and Programming class in February 2026.  It allows a user to log into the application and track their weight over time against a goal.  The same original artifact was used for all three enhancements.

[Original artifact files download](https://github.com/jwanagel-snhu/jwanagel-snhu.github.io/raw/refs/heads/main/cs360JonathanWanagelProjectThree.zip)

## Enhancement One - Software Design and Engineering
The original artifact is a full stack application with multiple screens and various logic to serve as a basis for my enhancement.  The artifact was enhanced by making a Windows version of the application written in C#.  For enhancement one, the components for the user interface, interaction logic, and data model showcase my skills around building a complete application for users that fulfill functional requirements.  It includes demonstrating skills in coding in C# and WPF to create the different screens of the application.

This enhancement demonstrates:
- Employ strategies for building collaborative environments that enable diverse audiences to support organizational decision-making in the field of computer science.
  - Demonstrated through good application coding structure and practices so diverse audiences can understand the code to make changes.
- Design, develop, and deliver professional-quality oral, written, and visual communications that are coherent, technically sound, and appropriately adapted to specific audiences and contexts.
  - Demonstrated by the application user interface that shows professional-quality communications to the user.
- Demonstrate an ability to use well-founded and innovative techniques, skills, and tools in computing practices for the purpose of implementing computer solutions that deliver value and accomplish industry-specific goals.
  - Demonstrated by the re-writing of the application in a new language and operating system.
- Develop a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources.
  - Demonstrated by both proper secure coding practices and the login functionality protecting access to user data.

**Reflection**

During the process of enhancing my artifact, I learned more about developing user interfaces in C# to be able to properly adapt the functionality from the Android version.  For example, utilizing the ListView component for displaying the weight tracking history and comparing to how the RecyclerView worked in Android.  Some challenges I faced were figuring out how to pass values between the various screens and how to sort the values when populating the ListView.

[Download for enhancement one](https://github.com/jwanagel-snhu/jwanagel-snhu.github.io/raw/refs/heads/main/CS499-Milestone%20Two.zip)


## Enhancement Two - Algorithms and Data Structure
The original artifact included very basic analytics reporting capability in that you can see the history of the weights the user has entered but without any calculations across the data or across multiple users.  It allows users to enter data about their weight journey, and the collection of this data across users allows for making an enhancement in analytics reporting that requires algorithm and data structure complexity to process the data and provide the analytics report.  The components involved for this enhancement are the data collected for the users, and a new Analytics Report page that is accessible from the File menu.  There are also new data model classes to support the report, an analytics service class containing the algorithm for calculating the report, and a set of unit tests that validate the algorithm functionality.

This enhancement demonstrates:
- Design and evaluate computing solutions that solve a given problem using algorithmic principles and computer science practices and standards appropriate to its solution while managing the trade-offs involved in design choices.
  - Demonstrated by the algorithm and data structures created to support the analytics report generation.  The algorithm was designed to have an O(n) time complexity considering n being the combined number of users and weight entry records.  It could also be considered O(u+w) if you separately considered u as number of users and w as number of weight entries.  This was achieved by using techniques such as extra variables to store working data, using an incremental average formula, and processing all of a user’s weight entry data in a single loop per user.
- Demonstrate an ability to use well-founded and innovative techniques, skills, and tools in computing practices for the purpose of implementing computer solutions that deliver value and accomplish industry-specific goals.
  - Demonstrated by converting the analytics report requirements into an algorithm for calculating them.  Providing analytics capabilities is a common industry need for providing valuable insights to make decisions.

**Reflection**

Some things I learned while making this enhancement were how to structure and test the algorithm implementation in C#.  For example, creating a dedicated class for the analytics algorithm code versus embedding in other places in the code such as the analytics report page.  Testing through the UI would have been very time consuming, so learning the details necessary for creating a unit testing project to implement many test cases to validate the algorithm’s implementation.  Some challenges were handling edge case details such as partial weeks of weight entries, and finding the algorithm for calculating an average incrementally.

[Download for enhancement two](https://github.com/jwanagel-snhu/jwanagel-snhu.github.io/raw/refs/heads/main/CS499-Milestone%20Three.zip)

## Enhancement Three - Databases
The original artifact was written using SQLite for its database engine that stores all users including their weight goal and weight entries.  Since the application utilizes a relational database engine for persistent storage of all data, the enhancement can demonstrate using NoSQL for that purpose.  The specific components involved include the data model classes and database repository class with the methods for interacting with the database.  The artifact was improved by rewriting the application to use MongoDB as a NoSQL database for storage and storing the user passwords as a secure hash value for better security.

This enhancement demonstrates:
- Design and evaluate computing solutions that solve a given problem using algorithmic principles and computer science practices and standards appropriate to its solution while managing the trade-offs involved in design choices.
  - Demonstrated by designing the NoSQL database schema to be an appropriate conversion from the relational database tables to store the application's data.
- Demonstrate an ability to use well-founded and innovative techniques, skills, and tools in computing practices for the purpose of implementing computer solutions that deliver value and accomplish industry-specific goals.
  - Demonstrated through implementing the new database schema and database coding skills to convert the application database logic from using a relational database to a NoSQL database.  Both relational and NoSQL databases are commonly used in industry applications.
- Develop a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources.
  - Demonstrated through using secure coding practices for storing passwords as a hash instead of the original password text.  This includes using a salt value and OWASP recommendations for using PBKDF2 SHA256 with 600,000 iterations ([OWASP Recommendation](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)).

**Reflection**

Some things I learned while making this enhancement were how to use MongoDB from Visual C# including how to connect to the database and make database update and retrieval operations.  I also learned how to hash passwords with secure practices in Visual C#.  The biggest challenge was adding the logic around creating and validating password hashes using .NET cryptographic libraries to follow the OWASP recommended practices.

[Download for enhancement three](https://github.com/jwanagel-snhu/jwanagel-snhu.github.io/raw/refs/heads/main/CS499-Milestone%20Four.zip)
