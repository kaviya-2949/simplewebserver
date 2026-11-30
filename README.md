# EX01 Developing a Simple Webserver
## Date:30-11-2026

## AIM:
To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:
```
from http.server import HTTPServer, BaseHTTPRequestHandler

content = """
<html>
<head>
<title>Top Indian IT Companies</title>
</head>
<body>
<table border="2" cellspacing="10" cellpadding="6">
<caption>Top 5 Revenue Generating Indian IT Companies</caption>
<tr>
<th>S.No</th>
<th>Company</th>
<th>Revenue (in ₹ Crore)</th>
</tr>
<tr>
<td>1</td>
<td>TCS</td>
<td>2,40,893</td>
</tr>
<tr>
<td>2</td>
<td>Infosys</td>
<td>1,53,670</td>
</tr>
<tr>
<td>3</td>
<td>HCLTech</td>
<td>1,09,913</td>
</tr>
<tr>
<td>4</td>
<td>Wipro</td>
<td>89,760</td>
</tr>
<tr>
<td>5</td>
<td>Tech Mahindra</td>
<td>51,996</td>
</tr>
</table>
</body>
</html>
"""

class myhandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("request received")
        self.send_response(200)
        self.send_header('content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())

server_address = ('', 8000)
httpd = HTTPServer(server_address, myhandler)
print("my webserver is running...")
httpd.serve_forever()
```



## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c412af3a-106e-428b-bc2a-249faead9378" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b52ef085-1dd0-47b4-ae2b-86103a584292" />




## RESULT:
The program for implementing simple webserver is executed successfully.
