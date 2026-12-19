# Ex08 CAMU Schedule using Bootstrap
## Date:19-12-2026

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
```
<html>
<head>
    <title>Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
    <center>
        
        
        <h1>SLOT TIME TABLE - HEMAVARSHA T K (26005666)</h1>
        <table class="table">
            <tr class="bg-warning">
                <th>Day/Time</th>
                <th>M0NDAY</th>
                <th>TUESDAY</th>
                <th>WEDNESDAY</th>
                <th>THURSDAY</th>
                <th>FRIDAY</th>
                <th>SATURDAY</th>
            </tr>
            <tr class="bg-info">
                <td>08:00-9:30</td>
                <td>CE</td>
                <td>FREE</td>
                <td>CE</td>
                <td>DE</td>
                <td>FREE</td>
                <td>PY</td>
                
            </tr>
            <tr class="bg-danger">
                <td>9:45-11:15</td>
                <td>DE</td>
                <td>EMPD</td>
                <td>FREE</td>
                <td>EMPD</td>
                <td>FREE</td>
                <td>FWAP</td>
            </tr>
            <tr class="bg-primary">
                <td>11:30-12:15</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>FREE</td>
                
              
            </tr>
            <tr class="bg-success">
                <td>12:15-01:00</td>
                <td>SCOFT MM</td>
                <td>WEEK OFF</td>
                <td>SCOFT MM</td>       
                <td>FREE</td>
                <td>WEEK OFF</td>   
                <td>SCOFT MM</td>
            </tr>
            <tr class="bg-warning">
                <td>01:15-02:45</td>
                <td>FREE</td>
                <td >BEE</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>FWAP</td>
                <td>FWAP</td>
            
            
            </tr>
            <tr class="bg-primary">
                <td>03:00-04:30</td>
                <td>EDM</td>
                <td>EDM</td>
                <td>PY</td>
                <td>FREE</td>   
                <td>PY</td>
                <td>FREE</td>
             
            </tr>
        </table>
           
           
           
           
            <br>
            <br>


        <h2>SUB CODE & NAME</h2>
        <table class="table">
           <tr class="bg-danger">
                <th>S.NO.</th>
                <th> SUBJECT CODE</th>
                <th> SUBJECT NAME</th>

            </tr>
            <tr class="bg-failure"> 
                <td>1</td>
                <td>19EN101</td>
                <td>COMMUNICATIVE ENGLISH</td>
            </tr>
            <tr class="bg-info">
                <td>2</td>
                <td>19EE404</td>
                <td>DIGITAL ELECTRONICS</td>
            </tr>
            <tr class="bg-warning">
                <td >3</td>
                <td>ECA</td>
                <td>SCOFT-M-SCOFT MENTOR MEET</td>
            </tr>
            <tr class="bg-success">
                <td>4</td>
                <td>19AI301</td>
                <td>PYTHON PROGRAMMING</td>
            </tr>
            <tr class="bg-danger">
                <td>5</td>
                <td>19EE305</td>
                <td>ELECTRICAL ELECTRONICS AND MEASUREMENT ENGINEERING</td>
            </tr>
            <tr class="bg-primary">
                <td>6</td>
                <td>19AI303</td>
                <td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
            </tr>
            <tr class="bg-success">
                <td>7</td>
                <td>19AI414</td>
                <td>FUNDAMETALS OF WEB APPLICATION DEVELOPMENT</td>
            </tr>
            <tr class="bg-warning">
                <td>8</td>
                <td>19AI302</td>
                <td>ENGINEERING DESIGN AND MODELLING</td>
            </tr>
            
           
        </table>
    </center>
</body>
</html>

    


```

## OUTPUT:

![alt text](image.png)
## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
