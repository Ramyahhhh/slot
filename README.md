# Ex03 Time Table
## Date:10-12-2026
## NAME:M RAMYA
## REF N0: 26017329

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.


## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f6fc;
            text-align: center;
        }

        img {
            width: 100px;
            height: 100px;
            margin-top: 15px;
        }

        h1 {
            color: #243b64;
        }

        table {
            width: 95%;
            margin: 25px auto;
            border-collapse: collapse;
            background-color: white;
        }

        th, td {
            border: 1px solid black;
            padding: 15px;
            text-align: center;
        }

        th {
            background-color: #243b64;
            color: white;
        }

        td {
            background-color: #e8f0fe;
        }

        .break {
            background-color: #ffe0b2;
            font-weight: bold;
        }
    </style>
</head>

<body>
    <img src="/static/logo.png" alt="college logo" height="100" width="150">
    <h1>TIME TABLE</h1>

    <table>
        <tr>
            <th>Timing</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
        </tr>

        <tr>
            <th>9:00 - 10:00</th>
            <td>Python Programming</td>
            <td>Statistics</td>
            <td>Communicative English</td>
            <td>Python Programming</td>
            <td>Statistics</td>
        </tr>

        <tr>
            <th>10:00 - 11:00</th>
            <td>Statistics</td>
            <td>Engineering Design and Modeling</td>
            <td>Python Programming</td>
            <td>Career Development Skills</td>
            <td>Communicative English</td>
        </tr>

        <tr>
            <th>11:00 - 12:00</th>
            <td>Communicative English</td>
            <td>Python Programming</td>
            <td>Statistics</td>
            <td>Engineering Design and Modeling</td>
            <td>Engineering Mechanics and Product Development</td>
        </tr>

        <tr>
            <th>12:00 - 1:00</th>
            <td class="break">Lunch Break</td>
            <td class="break">Lunch Break</td>
            <td class="break">Lunch Break</td>
            <td class="break">Lunch Break</td>
            <td class="break">Lunch Break</td>
        </tr>

        <tr>
            <th>1:00 - 2:00</th>
            <td>Engineering Design and Modeling</td>
            <td>Career Development Skills</td>
            <td>Engineering Mechanics and Product Development</td>
            <td>Statistics</td>
            <td>Python Programming</td>
        </tr>

        <tr>
            <th>2:00 - 3:00</th>
            <td>Career Development Skills</td>
            <td>Communicative English</td>
            <td>Engineering Design and Modeling</td>
            <td>Engineering Mechanics and Product Development</td>
            <td>Career Development Skills</td>
        </tr>

    </table>

</body>
</html>
```
## OUTPUT
## <img width="1885" height="727" alt="image" src="https://github.com/user-attachments/assets/988562c2-bb39-44b4-8428-3dee47a84a3a" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
