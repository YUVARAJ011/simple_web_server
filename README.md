# EX01 Developing a Simple Webserver

# Date:09-12-2026
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
            from http.server import HTTPServer, BaseHTTPRequestHandler
            
            content = """
            <html>
            <title>Top Software Industries</title>
            <body>
            <table border="2" cellspacing="10" cellpadding="6">
            <caption>Top 5 Revenue Generating Software Companies</caption>
            
            <tr>
            <th>s.no</th>
            <th>companies</th>
            <th>revenue</th>
            </tr>
            
            <tr>
            <td>1</td>
            <td>Microsoft</td>
            <td>65 billion</td>
            </tr>
            
            <tr>
            <td>2</td>
            <td>oracle</td>
            <td>29.6 billion</td>
            </tr>
            
            <tr>
            <td>3</td>
            <td>IBM</td>
            <td>29.1 billion</td>
            </tr>
            
            <tr>
            <td>4</td>
            <td>SAP</td>
            <td>6.4 billion</td>
            </tr>
            
            <tr>
            <td>5</td>
            <td>symantec</td>
            <td>5.6 billion</td>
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
# OUTPUT:
<img width="1455" height="777" alt="Screenshot 2026-12-09 114634" src="https://github.com/user-attachments/assets/00ee530f-eb4e-41e2-b7d0-426dac2ad0db" />

<img width="1067" height="545" alt="Screenshot 2026-12-09 114658" src="https://github.com/user-attachments/assets/73041134-4a78-4119-b4a5-e8b5acffe608" />


# RESULT:
The program for implementing simple webserver is executed successfully.
