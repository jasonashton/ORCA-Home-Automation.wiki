**Summary**

Jasper is an open source voice recognition software that can be viewed in its entirety at https://github.com/jasperproject.  The Jasper software will be used for voice recognition for the base station of the ORCA project.  Jasper is written in and requires Python 2.7, the user guide at http://jasperproject.github.io/documentation/ thoroughly explains the installation process, and is a necessary read. Jasper works using modules that are mini "programs".  Jasper passively listens for the user to say "Jasper", and once it detects its name it runs the mic.activeListen() function.  This function listens to the User's input and then checks the input against defined keywords in the modules.  The module whose keywords match those spoken by the user is run. In order to further enhance the abilities of Jasper, we have written several of our own modules found in our project. 


**Modules**

_AskWolf.py:_ This module is what gives Jasper its big brains.  The AskWolf module uses user input to communicate with the Wolfram Alpha API in order to find answers to millions of questions. Below is an explanation of the module.


    import re
    import urllib2
    appid = "******-**********"

    WORDS = ["I", "HAVE", "A" "QUESTION"]

    def isValid(text):
        """
            Returns True if the input is related to the meaning of life.
            Arguments:
            text -- user-input, typically transcribed speech
        """
        return bool(re.search(r'\bi have a question\b', text, re.IGNORECASE))
  
`"import re"`  
This is responsible for the return functions  
`"import urllib2"`  
This is responsible for accessing the Wolfram Alpha API.   
  
  
`appid = "******-**********"`  
this is the app id Wolfram Alpha requires in order to use their API, directions on how to obtain one are here, http://products.wolframalpha.com/api/ plans are to incorporate this into the profile.yml of jasper (if you don't know what is, go check it out in jasper documentation.)  
    
`WORDS = ["I", "HAVE", "A" "QUESTION"]`  
The variable `WORDS` is set equal to any of the keywords Jasper needs to recognize to determine which module to run.  In this case when jasper hears the words "I" "HAVE" "A" "QUESTION" the program will know this may be the module the user is requesting.  
    
`def isValid(text):`  
The AskWolf module will use this function to check if the keywords match this module, the argument "text" is the input the mic gathered from the users input.  
    
` return bool(re.search(r'\bi have a question\b', text, re.IGNORECASE))`  
This checks if the user input from the mic matches the string "I have a question".  If it does match than jasper now knows to use this module.  

    def getresponse(question, mic): #this sends the question to the server and retrieves a response
           mic.say("requesting an answer.")
           Input = question.replace(" ", "%20") # urlencoding works better
           url = ("http://api.wolframalpha.com/v2/query?appid=%s&input=%s&format=plaintext&podindex=2" %(appid, Input))
           response = urllib2.urlopen(url)
           mic.say("recieved an answer")
           getanswer(response, mic)`  
Above is the function called "getresponse".  This function will send the question the user asked to the Wolfram Alpha API and get a response that contains the answer. 