# Community Waste Collection and Reporting System

Course: PROG101 – Principles of Programming Logic and Design  
Institution: Limkokwing University of Creative Technology, Sierra Leone  
Project type: Logical design / Flowgorithm model  
Prepared by: Florizel Jacob Sefoi
Student ID: 905006430
Lecturer: MR James Kanga

## 1. Project Overview

The Community Waste Collection and Reporting System is a proposed digital solution for helping residents communicate waste-related concerns and access collection information in their communities in Sierra Leone.

The system presents a simple menu through which a user can:

1. Submit a waste report.
2. Check a waste collection schedule.
3. Register or update household details.
4. Exit the system.

This project demonstrates problem decomposition, input-process-output design, variables, data types, validation, decisions, repetition and modular thinking.

## 2. Problem Being Addressed

Residents may have difficulty reporting accumulated waste, identifying missed collections, or finding out when collection services are scheduled. Poor communication can delay responses and make sanitation planning harder.

The proposed system organizes the information a resident provides and gives clear feedback. It is a logical prototype; it does not connect to a live database or notify an actual sanitation team.

## 3. Main Features

- **Waste reporting:** collects the location, waste category and description; checks that required fields are completed; then displays a sample report reference.
- **Schedule lookup:** accepts an area and requested date, then displays a sample schedule result or explains that no schedule is available.
- **Household registration/update:** collects a household name, area and contact detail; checks required information; then confirms the sample registration.
- **Menu repetition:** returns the user to the main menu until the exit option is selected.

## 4. Files Included

| File | Description |
| --- | --- |
| `README.md` | Project overview, instructions, features and limitations |
| `Community_Waste_Collection_System.fprg` | Flowgorithm flowchart source file |

## 5. How to Open the Flowgorithm File

1. Install and open **Flowgorithm** on your computer.
2. Select **File → Open**.
3. Choose `Community_Waste_Collection_System.fprg`.
4. Use the Run or Step controls to test the flowchart.
5. Try each menu option, including invalid menu input and the exit option.

If your Flowgorithm version reports a file-format issue, create a new flowchart and reproduce the logic using the algorithm described below; Flowgorithm versions can differ in their saved XML format.

## 6. Main Algorithm

1. Start the program.
2. Set `continueUsing` to `True`.
3. While `continueUsing` is `True`:
   - Display the four menu options.
   - Read the user's menu choice.
   - If the choice is 1, collect and validate a waste report, then show a sample reference.
   - If the choice is 2, collect the area and date, then show a sample schedule result.
   - If the choice is 3, collect household details, validate required fields, and show a confirmation.
   - If the choice is 4, display a closing message and set `continueUsing` to `False`.
   - Otherwise, display an invalid-choice message.
4. End the program.

## 7. Sample Test Cases

| Test | Input / Action | Expected result |
| --- | --- | --- |
| 1 | Select menu option 1 and complete all report fields | Report confirmation and sample reference |
| 2 | Select option 1 and leave a required field blank | System asks for the missing information |
| 3 | Select option 2 | System asks for area and date and displays a sample schedule response |
| 4 | Select option 3 with name and area supplied | Household details confirmation |
| 5 | Select an invalid menu number | Invalid-choice message |
| 6 | Select option 4 | Closing message and program ends |

## 8. SDG Alignment

- **SDG 11 – Sustainable Cities and Communities:** supports cleaner, more organized communities.
- **SDG 3 – Good Health and Well-being:** better waste reporting may help reduce environmental health risks.
- **SDG 12 – Responsible Consumption and Production:** encourages responsible waste handling and disposal.

## 9. Limitations and Future Improvements

This is a classroom logic prototype. It does not save records permanently, generate truly unique report IDs, retrieve a real collection timetable, or send notifications. A future implementation could add a database, verified collection schedules, secure user accounts, SMS support, report tracking and role-based access.

Only fictional/sample information should be used when demonstrating the prototype. Do not place real household contact details or private reports in a public code repository.

## 10. Version Control

Suggested repository name:

`PROG101_Assignment1_StudentName_StudentID`

Suggested commit messages:

- `Add project README`
- `Create main Flowgorithm menu`
- `Add report and schedule branches`
- `Add household registration branch`
- `Update project documentation`

---

**Important:** Replace the student placeholders before submission and test the Flowgorithm file on the version installed on your computer.
