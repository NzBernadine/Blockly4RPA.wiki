# TagUI for Python 

	Blocks

## CORE FUNCTIONS
### r.init(),r.close(),r.pack(),r.update()  
The following block contains different rpa calling functions, such as:  
* **init()**: with no parameter, start TagUI  
* **close()**: close TagUI, Chrome browser, SikuliX  
* **pack()**: for deploying package without internet  
* **update()**: for updating package without internet  

### **r.init(_visual_automation = False, chrome_browser = True_), r.init(_visual_automation/chrome_browser/turbo = False_)**  
These following blocks start tagui in python with different specifications (parameter) is equivalent to init(...)  
_Example_    
> turbo runs the program at 10x faster than the normal speed 


## BASIC FUNCTIONS 
### r.url(_url_)  
The following block goes to the web URL if no parameter is given gets the URL of the current web page. Take the URL as a string.  
_Example_  
> r.url(‘https://www.statista.com/statistics/249396/top-youtube-videos-views/’)  
	
### r.click(_element_identifier_), r.rclick(_element_identifier_), r.dclick(_element_identifier_), r.hover(_element_identifier_)  
The following block contains different function calls which are:  
* **click**(_element_identifier_) : Left clicks on the identifier.  
* **rclick**(_element_identifier_) : Right clicks on the identifier.  
* **dclick**(_element_identifier_) : Double left-clicks on the identifier.  
* **hover**(_element_identifier_): Moves mouse cursor to the identifier.  
_element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Point](https://tagui.readthedocs.io/en/latest/main_concepts.html#point)(integer), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string)  

_Example_     
> r.click (‘#mainconcepts’)    
> r.dclick (‘//nav/div/div[2]/ul/li[4]/ul/li[1]/a’)    
> r.rclick(500,200)    
> r.hover (‘button.png’)    

### r.type(_element_identifier, text_to_type_)  
The following block types into a web input. You can use [clear] to clear the field and [enter] to hit the Enter key.  
_element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Point](https://tagui.readthedocs.io/en/latest/main_concepts.html#point)(integer), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string)   
_Example_ 
> r.type(‘//input[@name="search"’]’,  ‘[clear]John Wick[enter]’)   

### r.select(_element_identifier, option_value_) 
The following block selects a dropdown option in a web input.  
The _element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Point](https://tagui.readthedocs.io/en/latest/main_concepts.html#point)(integer)   
The _option_value_ can be text or point.  
_Example_  
> r.select('#agent5’, ‘leo’)  

### r.read(_element_identifier_) 
This following block gets some text or value and return it content.   
_element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string), [Region](https://tagui.readthedocs.io/en/latest/main_concepts.html#region)(x1,y1)(x2,y2)     
_Example_  
> r.read(frame.png)  
> r.read(500, 200, 600, 400)  

### r.snap(_element_identifier, filename_to_save_), r.dump(_text_to_dump, filename_to_save_), r.write(_text_to_write, filename_to_save_)   
The following block contains different function calls which are:  
* **snap**(_element_identifier, filename_to_save_): Saves a screenshot of the whole page, an element or a region.  
_element_identifier_ can be [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string), [Region](https://tagui.readthedocs.io/en/latest/main_concepts.html#region)(x1,y1)(x2,y2)  
* **dump**(_text_to_dump, filename_to_save_): Saves text to a new file.  
_text_to_dump_ is a text   
* **write**(_text_to_write, filename_to_save_): Saves a new line of text to an existing file.  
_text_to_write_ is a text   
_filename_to_save_ is the file name to save to.  
   
_Example_    
> r.snap(‘page’,’webpage.png’)  
> r.dump('hello world','report.txt')  

### r.load(_filename_to_load_)  
The following block loads file content and returns it.  
_Example_   
> r.load('text.txt')  

### r.ask(_text_to_prompt_)    
The following block loads file content to a variable.  
_Example_   
> r.ask('what is your name')  

## PRO FUNCTIONS  

### r.telegram(_telegram_id, text_to_send_)  
The following block sends a Telegram notification, for example, to update on automation completion or exception.  
First, message [@taguibot](https://t.me/taguibot) to authorise it to send messages to your Telegram.  
The id can be an integer or a string.   
_Example_   
> r.telegram(1234567890,  “Hello Alena,\n\nYour HR onboarding bot has completed successfully.”)  

### r.keyboard(_keys_and_modifiers _)  
This following block enters keystrokes directly  
_Example_   
> r.keyboard("[alt][space]")  


### r.mouse(_'down' or 'up'_)  
The following block explicitly sends a mouse event at the current mouse position.  
_Example_   
> r.mouse('down')  

### r.wait(_delay_in_seconds_)  
This following block explicitly waits for some time.  
The default time is 5 second   
_Example_
> r.wait(2.5)  

### r.table(_table number or XPath, filename_to_save_), r.upload(_element_identifier, filename_to_upload_)  
The following block contains different rpa function calls which are   
* **table**(_table number or XPath, filename_to_save_): Saves table data to a CSV file, based on the table number on the webpage or its XPath identifier.  
* **upload**(_element_identifier, filename_to_upload_): Uploads file to a website.  
_element_identifier_ can only be a CSS  
 
_Example_   
> r.table(“//table[@name='report']”, ‘report.csv’)  

### r.download(_download_url, filename_to_save_), r.unzip(_file_to_unzip, unzip_location_), r.frame(_main_frame id or name, sub_frame_)  
The following block contains different rpa function calls which are:   
* **download**(_download_url, filename_to_save_): download from URL to file  
* **unzip**(_file_to_unzip, unzip_location_): unzip the zip file to the specified location  
* **frame**(_main_frame id or name, sub_frame_): set web frame  
_filename_to_save, filename_to_save, sub_frame_ are optional.  
if destionation file omits, download and unzip into current folder.
**frame() to reset** 
 
_Example_  
> r.download('http://rpachallenge.com/assets/downloadFiles/challenge.xlsx')  

### r.popup(_string_in_url_)  
The following block set the context to the web popup tab.    
_string_in_url_ left empty reset to the main page.  
_Example_  
> r.popup('supplychainmanagement')  

### r.run(_command_to_run_), r.dom(_statement_to_run_)   
The following block contains different rpa functions calls which are:   
* **run**(_command_to_run_): Runs a command in Command Prompt or Terminal and return the output  
* **dom**(_statement_to_run_): Runs code in the browser dom and saves returned value    
_statement_to_run_ is javascript code 
 
_Example_  
> r.dom('window.open("https://developer.automationanywhere.com/challenges/AutomationAnywhereLabs-POTrackingLogin.html")')  
The box allows you to choose which command you want to perform   
	
### r.vision(_command_to_run_)  
This following block runs Sikuli code.   
_command_to_run_ is a Python code for SikuliX  
_Example_  
> r.vision('Screen(1).click("d:/tagui/img1.png")')  

### r.timeout(_timeout_in_seconds_)  
The following block Changes the auto-wait timeout when waiting for web elements to appear. The default time is 10 seconds.   
_timeout_in_seconds_ blank returns current timeout   
_Example_  
> Leave the timeout to default.   


## HELPER FUNCTIONS 
### r.exist(_element_identifier_), present(_element_identifier_)  
The following block contains different function calls for rpa, which are:  
* **exist**(_element_identifier_): Waits until the timeout for an element to exist and returns  
* **present**(_element_identifier_): immediately return if the element exists or not at the moment   
_element_identifier_ can be  [DOM](https://tagui.readthedocs.io/en/latest/main_concepts.html#dom)(string), [XPath](https://tagui.readthedocs.io/en/latest/main_concepts.html#xpath)(string), [Image](https://tagui.readthedocs.io/en/latest/main_concepts.html#image)(string) identifiers.  

_Example_  
> r.present('Out of stock')  
> r.exist('(//*[@class="order-item"])[1]//*[@class="item-pic"]')  

### r.count(_element_identifier_)  
The following block gets the number of elements matching the identifier specified as integer   
_Example_   
> rows = r.count('table-rows')  

### r.clipboard(_text_to_put_)  
The following block puts text onto the clipboard, if _text_to_put_ omited returns the clipboard text  
_Example_   
> Put the text use keyboard to copy.   
> r.clipboard('hello world')  
> r.keyboard(‘[ctrl]v’)  

### r.get_text(_source_text, left, right, count = 1_)  
The following block extracts text between 2 provided anchors from given text, left and right   
_Example_   
> pdf_text = 'Name: John State: Texas City: Plano Contact: ...'  
> name = r.get_text(pdf_text, 'Name:', 'State:')  
> state = r.get_text(pdf_text, 'State:', 'City:')  
> city = r.get_text(pdf_text, 'City:', 'Contact:')  

### r.del_chars(_source_text, characters_)  
The following block cleans data by removing provided character(s) from given text.  
_Example_   
> pdf_text = 'Name: John State: Texas City: Plano Contact: ...'   
> text = r.del_chars(pdf_text,'\\n\\t:')  


### r.mouse_xy(), r.mouse_x(), r.mouse_y()  
The following block contains different function call for rpa, which are:  
* **mouse_xy**(): gets the x, y coordinates of the current mouse position.   
* **mouse_x**(): gets the x coordinate of the current mouse position as a number  
* **mouse_y**(): gets the y coordinate of the current mouse position as a number 
  
_Example_   
> Move the mouse to the current x coordinate of the mouse plus 300 on the horizontal axis   
> r.hover(r.mouse_x() + 300, r.mouse_y())   

### r.title(), r.text()  
The following block contains different function call for rpa, which are:  
* **title**(): gets the title of the current web page as a string  
* **text()**: gets all text content of the current web page as a string
	 
### r.timer()
The following blocks return time elapsed in sec between calls as a float.


