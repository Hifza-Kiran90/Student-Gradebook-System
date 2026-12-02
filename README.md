Student Gradebook Management System
A console-based Student Gradebook Management System developed in
C++. The program allows users to manage student records, maintain
subject-wise marks, calculate grades and GPA, rank students, and
generate academic reports.
Features
- Add students with a unique student ID and name.
- View student records and their subject-wise marks.
- Search students using the available student information.
- Update marks for an existing student.
- Remove student records when they are no longer required.
- Calculate grades and GPA from subject marks.
- Rank students according to GPA, including shared ranks for equal
  GPAs.
- Generate reports, including:
  - Top-performing students
  - Subject-wise average marks
  - Pass/fail statistics
- Save and load records using file handling.
- Input validation for invalid values, duplicate IDs, duplicate
  subject names, and marks outside the accepted range.
- Dynamic memory management for student and subject data.
Technologies Used
- Language: C++
- Standard: C++11
- Libraries: iostream, fstream, string
- Core concepts: Structures, functions, arrays, pointers, dynamic
  memory allocation, searching, sorting, and file handling.
Getting Started
1. Clone the repository
git clone https://github.com/YOUR-USERNAME/Student-Gradebook-System.git
Replace YOUR-USERNAME with your GitHub username.
2. Open the project folder
cd Student-Gradebook-System
3. Compile the program
If you have GCC installed, run:
g++ -std=c++11 -Wall -Wextra -pedantic Student_Gradebook_Final_10_10.cpp -o gradebook
4. Run the program
On Windows:
gradebook.exe
On Linux or macOS:
./gradebook
If your source file has a different name, replace
Student_Gradebook_Final_10_10.cpp in the compile command with the
actual filename.

GPA and Grading Policy
The current program uses the following project-defined GPA scale:

Marks      GPA
85--100      4.0
80--84       3.7
75--79       3.3
70--74       3.0
65--69       2.7
60--64       2.3
55--59       2.0
50--54       1.0
Below 50     0.0

Letter grades are assigned as follows:

  Marks      Letter Grade
  80--100    A
70--79     B
55--69     C
50--54     D
Below 50   F

Note: These grading bands are defined for this project and should
not be treated as an official university grading policy. Subjects are
currently treated with equal weight; credit hours are not included in
GPA calculation.
Data Storage
Student records are stored in a local file by the program. The
application loads saved records when started and saves changes through
its file-handling functionality. Keep the generated data file in the
appropriate project folder so the program can access it.
Project Structure
Student-Gradebook-System/
├── Student_Gradebook_Final_10_10.cpp
└── README.md
The source filename shown above is the expected filename for the compile
command. Update it if you upload the .cpp file under another name.
Learning Outcomes
This project demonstrates practical use of fundamental C++ programming
concepts, including:
- Modular programming with functions
- Working with structures and arrays
- Pointer handling and dynamic memory allocation
- Input validation and defensive programming
- Searching and sorting records
- Reading from and writing to files
Author
Roshaan Shahzad
If you find an issue or have a suggestion for improvement, feel free to
open an issue or submit a contribution.
