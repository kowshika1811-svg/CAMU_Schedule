# Ex08 CAMU Schedule using Bootstrap
## Date:

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
<!DOCTYPE html>
<html>
<head>
    <title>CAMU Schedule</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

<div class="container mt-5">

    <h1 class="text-center text-primary mb-4">
        CAMU Class Schedule
    </h1>

    <div class="card shadow">
        <div class="card-header bg-primary text-white text-center">
            <h4>Weekly Timetable</h4>
        </div>

        <div class="card-body table-responsive">

            <table class="table table-bordered table-striped text-center">

                <thead class="table-dark">
                    <tr>
                        <th>Day</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:15 - 12:15</th>
                        <th>1:00 - 2:00</th>
                        <th>2:00 - 3:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>Python</td>
                        <td>Maths</td>
                        <td>English</td>
                        <td>Physics</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>Maths</td>
                        <td>Python</td>
                        <td>Physics</td>
                        <td>Lab</td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>English</td>
                        <td>Physics</td>
                        <td>Python</td>
                        <td>Maths</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Python</td>
                        <td>English</td>
                        <td>Maths</td>
                        <td>Physics</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>Physics</td>
                        <td>Maths</td>
                        <td>Python</td>
                        <td>English</td>
                        <td>Library</td>
                    </tr>
                </tbody>

            </table>

        </div>
    </div>

    <p class="text-center text-muted mt-3">
        © 2026 CAMU Student Schedule
    </p>

</div>

</body>
</html>


## OUTPUT:
<img width="1253" height="462" alt="bootstrap" src="https://github.com/user-attachments/assets/4cefd817-94ee-45eb-8f19-19a3251fcee7" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
