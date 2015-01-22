**Summary**

Jasper is open source voice recognition software that can be viewed in its entirety at https://github.com/jasperproject.  The Jasper software will be used for voice recognition software for the base station for this project.  Jasper is written in python 2.7 and therefore python 2.7 is required, but fear not for the jasper documentation is brilliant and explains every step on how to successfully install and use Jasper.  The documentation can be found at http://jasperproject.github.io/documentation/ read through it and gain a good knowledge of how jasper works, it will help I promise.  In short summary and for the purposes of this project Jasper works using modules.  Jasper passively listens for its name, jasper, and once it detects its name it runs the mic.activeListen() function.  This function listens to the Users inputs and then checks the input against keywords in all the modules.  The module whose keywords match those of the user is that run and the action is carried out. In order to further enhance the abilities of Jasper, thanks to its open sourceness, we have written several of our own modules all found on our github.  In the Modules section of this page you will find an explanation of how all these modules work. 


**Modules**

_AskWolf.py:_ This module is what gives Jasper its big brains.  The AskWolf module use's user input to communicate with the Wolfram Alpha API in order to find answers on millions of questions. Below I'll explain how the code works. 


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

Let's start with the imports.  
`"import re"`  
This is responsible for the return functions  
`"import urllib2"`  
This is responsible for the work we do with accsessing the Wolfram Alpha API.  We'll see these come into play later.  
  
Next is the  
`appid = "******-**********"`  
this the app id Wolfram Alpha requires in order to use there API, directions on how to obtain one are here http://products.wolframalpha.com/api/ plans are to incorporate this into the profile.yml of jasper (if you don't know what is, go check it out in jasper documentation.)  
  
Moving on we come to the keywords.  
`WORDS = ["I", "HAVE", "A" "QUESTION"]`  
The variable `WORDS` is set equal to any of the keywords the jasper needs to recognize for jasper to know which module to run.  So in this case when jasper hears the words "I" "have" "a" "question" it will know this may be the module the user is requesting.  
  
Once we have the keywords next is the first function of the program.  
`def isValid(text):`  
The AskWolf module will use this function to check if the keywords match this module, the argument "text" is the input the mic gathered from the users input.  
  
Within the isValid function the return bool is found.  
` return bool(re.search(r'\bi have a question\b', text, re.IGNORECASE))`  
this checks if the user input from the mic matches the string "I have a question".  If it does match than jasper now knows to use this module.  
