# 📊 Student Marks Analysis System Using C

## 📌 Project Overview

The Student Marks Analysis System is a C program that analyses the marks obtained by a student in a set of subjects.

It stores the marks using a one-dimensional integer array and uses loops to process the values.

The program calculates total marks, average, highest mark, lowest mark, number of passed subjects and number of failed subjects. It also determines the overall result and grade.

## 🎯 Aim

To develop a C program using one-dimensional arrays to analyse student marks and calculate total, average, highest, lowest, pass count, fail count and grade.

## 🎯 Objectives

- To store subject marks using a one-dimensional array.
- To calculate total and average marks using loops.
- To identify the highest and lowest marks.
- To count passed and failed subjects.
- To determine the overall result and grade using decision-making statements.
- To validate the number of subjects and mark range.

## 🛠️ Technologies Used

- Programming Language: C
- Compiler: GCC
- Editor: VS Code / Code::Blocks
- Operating System: Windows / Linux / macOS

## 📚 Concepts Used

- One-Dimensional Arrays
- For Loop
- Do-While Loop
- If-Else Statements
- Functions
- Arithmetic Operators
- Constants and Macros
- Input Validation

## ⚙️ Features

- Accepts marks for a maximum of 10 subjects.
- Validates marks between 0 and 100.
- Calculates total marks.
- Calculates average marks.
- Finds highest and lowest marks.
- Counts passed and failed subjects.
- Displays overall PASS or FAIL result.
- Assigns grades based on average marks.

## 📐 Rules Used

- Maximum subjects: 10
- Minimum subjects: 1
- Valid mark range: 0 to 100
- Pass mark: 40
- Overall result is PASS only when all subjects are passed.

### Grade System

| Average | Grade |
|---|---|
| 90 and above | A+ |
| 80 – 89.99 | A |
| 70 – 79.99 | B |
| 60 – 69.99 | C |
| Below 60 | D |
| Any subject failed | F |

## 📂 Project Structure

```text
student-marks-analysis-c/
│
├── student_marks.c
├── README.md
└── Student_Marks_Analysis_Report_Final.pdf
```

## ▶️ How to Run

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/student-marks-analysis-c.git
```

**Step 2: Open the project folder**

```bash
cd student-marks-analysis-c
```

**Step 3: Compile the program**

```bash
gcc student_marks.c -o student_marks
```

**Step 4: Run the program**

```bash
./student_marks
```

For Windows:

```bash
student_marks.exe
```

## 💻 Sample Output

```text
===== STUDENT MARKS ANALYSIS SYSTEM =====
Enter number of subjects (1-10): 5

Enter mark for subject 1 (0-100): 95
Enter mark for subject 2 (0-100): 88
Enter mark for subject 3 (0-100): 76
Enter mark for subject 4 (0-100): 92
Enter mark for subject 5 (0-100): 84

========== STUDENT MARKS REPORT ==========

Subject 1 : 95
Subject 2 : 88
Subject 3 : 76
Subject 4 : 92
Subject 5 : 84

-----------------------------------------
Total Marks   : 435 / 500
Average       : 87.00
Highest Mark  : 95
Lowest Mark   : 76
Subjects Pass : 5
Subjects Fail : 0

Overall Result: PASS
Grade         : A

=========================================
```

## 🧪 Test Cases

| Test | Input | Expected Result |
|---|---|---|
| 1 | 95, 88, 76, 92, 84 | PASS, Grade A |
| 2 | 80, 35, 67, 90 | FAIL, Grade F |
| 3 | 40, 40, 40 | PASS, Grade D |
| 4 | 105, 75 | Reject 105 and re-enter |
| 5 | Number of subjects = 0 or 11 | Invalid number of subjects |

## 🌍 Applications

- Student academic performance analysis.
- Automatic mark calculation.
- Result processing systems.
- Educational management systems.
- Basic student assessment applications.

## 👥 Team Members

1. **Deepika D** – 7376261EC151
2. **Aakarshana K** – 7376261EC104
3. **Anusri B** – 7376261EC121

**Team Number:** 7

## 🎓 Course Details

- Institution: Bannari Amman Institute of Technology
- Department: Electronics and Communication Engineering
- Course Code: 26GE005
- Course Name: Problem Solving Using C
- Course Faculty: Satheesh Kumar
- Academic Year: 2026–2027
- Semester: I
- Project Title: Student Marks Analysis System

## 🏁 Conclusion

The Student Marks Analysis System stores subject marks in a one-dimensional array and processes them using loops and decision-making statements.

It calculates total, average, highest and lowest marks, counts passed and failed subjects, and displays the overall result and grade.

The project provides practical experience in arrays, loops, operators, conditional statements and functions in C.

## 🚀 Future Enhancements

- Support multiple students.
- Store student records in files.
- Add subject names.
- Generate class-wise statistics.
- Rank students.
- Produce printable mark sheets.

## 📖 References

1. Brian W. Kernighan and Dennis M. Ritchie, The C Programming Language, 2nd Edition.
2. Reema Thareja, Programming in C.
3. Yashavant Kanetkar, Let Us C.
4. GCC Documentation: https://gcc.gnu.org/onlinedocs/
