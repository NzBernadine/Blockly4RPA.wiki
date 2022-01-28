# TagUI for Python 

	Blocks

## CORE FUNCTIONS
### **r.init(),r.close(),r.pack(),r.update()**  
The following block contains different rpa calling functions, such as:  
* **init()**: with no parameter, start TagUI  
* **close()**: close TagUI, Chrome browser, SikuliX  
* **pack()**: for deploying package without internet  
* **update()**: for updating package without internet  

### **r.init()**  
These following blocks start tagui in python with different specifications (parameter) is equivalent to init(...)  
_Example_    
> turbo runs the program at 10x faster than the normal speed 


## BASIC FUNCTIONS 
### **r.url()**  
The following block goes to the web URL if no parameter is given gets the URL of the current web page. Take the URL as a string.  
_Example_  
> r.url(‘https://www.statista.com/statistics/249396/top-youtube-videos-views/’)  
	
### **r.click(), r.rclick(), r.dclick(), r.hover()**  
The following block contains different function calls which are:  
* **click**(elmnt) : Left clicks on the identifier.  
* **rclick**(elmnt) : Right clicks on the identifier.  
* **dclick**(elmnt) : Double left-clicks on the identifier.  
* **hover**(elmnt): Moves mouse cursor to the identifier.  
Identifier can be DOM (string), XPath (string), Point(integer), Image(string)  

_Example_     
> r.click (‘#mainconcepts’)    
> r.dclick (‘//nav/div/div[2]/ul/li[4]/ul/li[1]/a’)    
> r.rclick(500,200)    
> r.hover (‘button.png’)    

### **r.type**()  
The following block types into a web input. You can use [clear] to clear the field and [enter] to hit the Enter key.  
First parameter can be DOM (string), XPath (string), Point(integer), Image(string), second parameter is the text to type (string)   
_Example_ 
> r.type(‘//input[@name="search"’]’,  ‘[clear]John Wick[enter]’)   

### **r.select()**  
The following block selects a dropdown option in a web input.  
The first parameter can be DOM (string), XPath (string), Point(integer), the second parameter can be option value, text or point.  
_Example_  
> r.select('#agent5’, ‘leo’)  

### **r.read()**  
This following block gets some text or value and return it content . Its identifier can be DOM (string), XPath (string), Image(string), Region (x1,y1)(x2,y2)  
_Example_  
> r.read(frame.png)  
> r.read(500, 200, 600, 400)  

### **r.snap(), r.dump(), r.write()**  
The following block contains different function calls which are:  
* **snap**(elmnt, file): Saves a screenshot of the whole page, an element or a region.  
Its identifier can be DOM (string), XPath (string), Image(string), Region (x1,y1)(x2,y2)  
* **dump**(elmnt, file): Saves text to a new file.  
Element is a text   
* **write**(elmnt, file): Saves a new line of text to an existing file.  
Element is a text   
The Second parameter is the file name to save to.  
   
_Example_    
> r.snap(‘page’,’webpage.png’)  
> r.dump('hello world','report.txt')  

### **r.load()**  
The following block loads file content and returns it.  
_Example_   
> r.load(‘text.txt)  

### **r.ask()**  
The following block loads file content to a variable.  
_Example_   
> r.ask('what is your name')  

## PRO FUNCTIONS  

### **r.telegram()**  
The following block sends a Telegram notification, for example, to update on automation completion or exception.  
First, message @taguibot to authorise it to send messages to your Telegram.  
The id can be an integer or a string.   
_Example_   
> r.telegram(1234567890,  “Hello Alena,\n\nYour HR onboarding bot has completed successfully.”)  

**r.keyboard()**  
This following block enters keystrokes directly  
_Example_   
> r.keyboard("[alt][space]")  


### **r.mouse()**  
The following block explicitly sends a mouse event at the current mouse position.  
_Example_   
> r.mouse('down')  

### **r.wait()**  
This following block explicitly waits for some time.  
The default time is 5 second   
_Example_
> r.wait(2.5)  

### **r.table(), r.upload()**  
The following block contains different rpa function calls which are   
* **table**(elmnt, file): Saves table data to a CSV file, based on the table number on the webpage or its XPath identifier.  
* **upload**(elmnt, file): Uploads file to a website.  
Elmnt can only be a CSS  
 
_Example_   
> r.table(“//table[@name='report']”, ‘report.csv’)  

### **r.dowload(), r.unzip(), r.frame()**  
The following block contains different rpa function calls which are:   
* **download**(URL, file): download from URL to file  
* **unzip**(elmnt, file): unzip the zip file to the specified location  
* **frame**(frame, sub-frame): set web frame  
File and sub-frame are optional.  
Download and unzip at the directory as your current folder. 
 
_Example_  
> r.download('http://rpachallenge.com/assets/downloadFiles/challenge.xlsx')  

### **r.popup()**  
The following block set the context to the web popup tab. No parameter to reset to the main page.  
_Example_  
> r.popup('supplychainmanagement')  

### **r.run(), r.dom()**   
The following block contains different rpa functions calls which are:   
* **run**(command): Runs a command in Command Prompt or Terminal and return the output  
* **dom**(statement): Runs code in the browser dom and saves returned value    
 statement is javascript code 
 
_Example_  
> r.dom('window.open("https://developer.automationanywhere.com/challenges/AutomationAnywhereLabs-POTrackingLogin.html")')  
The box allows you to choose which command you want to perform   
	
### **r.vision()**  
This following block runs Sikuli code. The command is a Python code for SikuliX  
_Example_  
> r.vision('Screen(1).click("d:/tagui/img1.png")')  

### **r.timeout()**  
The following block Changes the auto-wait timeout when waiting for web elements to appear. The default time is 10 seconds.   
_Example_  
> Leave the timeout to default.   


## HELPER FUNCTIONS 
### **r.exist(), present()**  
The following block contains different function calls for rpa, which are:  
* **exist**(elmnt): Waits until the timeout for an element to exist and returns  
* **present**(elmnt): immediately return if the element exists or not at the moment   
The element can be DOM, XPath, Image identifiers.  

_Example_  
> r.present('Out of stock')  
> r.exist('(//*[@class="order-item"])[1]//*[@class="item-pic"]')  

### **r.count()**  
The following block gets the number of elements matching the identifier specified as integer   
_Example_   
> rows = r.count('table-rows')  

### **r.clipboard()**  
The following block puts text onto the clipboard, or gets the clipboard text  
_Example_   
> Put the text use keyboard to copy.   
> r.clipboard('hello world')  
> r.keyboard(‘[ctrl]v’)  

### **r.get_text()**  
The following block extracts text between 2 provided anchors from given text, left and right   
_Example_   
> pdf_text = 'Name: John State: Texas City: Plano Contact: ...'  
> name = r.get_text(pdf_text, 'Name:', 'State:')  
> state = r.get_text(pdf_text, 'State:', 'City:')  
> city = r.get_text(pdf_text, 'City:', 'Contact:')  

### **r.del_chars()**  
The following block cleans data by removing provided character(s) from given text.  
_Example_   
> pdf_text = 'Name: John State: Texas City: Plano Contact: ...'   
> text = r.del_chars(pdf_text,'\\n\\t:')  


### **r.mouse_xy(), r.mouse_x(), r.mouse_y()**  
The following block contains different function call for rpa, which are:  
* **mouse_xy**(): gets the x, y coordinates of the current mouse position.   
* **mouse_x**(): gets the x coordinate of the current mouse position as a number  
* **mouse_y**(): gets the y coordinate of the current mouse position as a number 
  
_Example_   
> Move the mouse to the current x coordinate of the mouse plus 300 on the horizontal axis   
> r.hover(r.mouse_x() + 300, r.mouse_y())   

### **r.title(), r.text()**  
The following block contains different function call for rpa, which are:  
* **title**(): gets the title of the current web page as a string  
* **text()**: gets all text content of the current web page as a string
	 
### **r.timer()**
The following blocks return time elapsed in sec between calls as a float.


