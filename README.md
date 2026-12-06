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
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>CAMU Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-primary">
        <div class="container-fluid">
            <a class="navbar-brand fw-bold" href="#">
                CAMU Schedule
            </a>
        </div>
    </nav>

    <!-- Main Heading -->
    <div class="container mt-4">

        <div class="text-center mb-4">
            <h2 class="text-primary fw-bold">
                STUDENT CLASS TIMETABLE
            </h2>

            <p class="text-muted">
                Academic Schedule - 2026
            </p>
        </div>

        <!-- Student Details -->
        <div class="card mb-4">
            <div class="card-body">
                <h5 class="card-title">Student Information</h5>

                <p class="mb-1">
                    <strong>Name:</strong> M. Lithish Adithya
                </p>

                <p class="mb-1">
                    <strong>Department:</strong> CSE - Cyber Security
                </p>

                <p class="mb-0">
                    <strong>College:</strong> Saveetha Engineering College
                </p>
            </div>
        </div>

        <!-- Timetable -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover text-center align-middle">

                <thead class="table-primary">
                    <tr>
                        <th>Day</th>
                        <th>8:00 - 9:30</th>
                        <th>9:45 - 11:15</th>
                        <th>11:15 - 1:15</th>
                        <th>1:15 - 2:45</th>
                        <th>3:00 - 4:30</th>
                    </tr>
                </thead>

                <tbody>

                    <tr>
                        <th>Monday</th>
                        <td>FWAD</td>
                        <td>Digital Electronics</td>
                        <td rowspan="5" class="table-warning fw-bold">
                            LUNCH BREAK
                        </td>
                        <td>Python Programming</td>
                        <td>Practical Session</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>FWAD</td>
                        <td>Python Programming</td>
                        <td>Digital Electronics</td>
                        <td>Library</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td colspan="2" class="table-danger fw-bold">
                            HOLIDAY
                        </td>
                        <td colspan="2" class="table-danger">
                            HOLIDAY
                        </td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Python Programming</td>
                        <td>FWAD</td>
                        <td>Digital Electronics</td>
                        <td>Practical Session</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>Digital Electronics</td>
                        <td>FWAD</td>
                        <td>Python Programming</td>
                        <td>Library</td>
                    </tr>

                </tbody>

            </table>

        </div>

    </div>

    <!-- Footer -->
    <footer class="bg-primary text-white text-center p-3 mt-4">
        <p class="mb-1">Designed by M. Lithish Adithya</p>
        <p class="mb-0">© 2026 CAMU Schedule</p>
    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">
    </script>

</body>
</html>


## OUTPUT:
<img width="1917" height="1015" alt="image" src="https://github.com/user-attachments/assets/06e168f2-3c40-4b06-b396-cfc44c8a72c3" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
