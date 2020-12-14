CLASSES
    
    class colors(builtins.object)
     |  Colors class:reset all colors with colors.reset; two subclasses:
     |  fg for foreground and bg for background; use as colors.subclass.colorname. 
     |  i.e. colors.fg.red or colors.bg.green also, the generic bold, disable, 
     |  underline, reverse, strike through, and invisible work with the main class
     |  i.e. colors.bold
     |  
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  bg = <class 'usefulpy.formatting.colors.bg'>
     |  
     |  bold = '\x1b[01m'
     |  
     |  disable = '\x1b[02m'
     |  
     |  fg = <class 'usefulpy.formatting.colors.fg'>
     |  
     |  invisible = '\x1b[08m'
     |  
     |  reset = '\x1b[0m'
     |  
     |  reverse = '\x1b[07m'
     |  
     |  strikethrough = '\x1b[09m'
     |  
     |  underline = '\x1b[04m'
    
    class multline(builtins.object)
     |  multline(*strings)
     |  
     |  multi line string character stuff... in progress
     |  
     |  Methods defined here:
     |  
     |  __add__(self, other)
     |  
     |  __init__(self, *strings)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  __mul__(self, other)
     |  
     |  __radd__(other, self)
     |  
     |  __repr__(self)
     |      Return repr(self).
     |  
     |  __rmul__(other, self)
     |  
     |  __str__(self)
     |      Return str(self).
     |  
     |  extend(self, other, center=None)
     |  
     |  getcolumn(self, line=0)
     |  
     |  getheight(self)
     |  
     |  getrow(self, line=0)
     |  
     |  getwidth(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS

    ComposeNumber(integer: int)
        Converts a number into a string, fails if number is bigger than
        999999999999999999999999999999 (nine hundred ninety nine octillion nine hundred ninety nine septillion nine hundred ninety nine hexillion nine hundred ninety nine quitillion nine hundred ninety nine quatrillion nine hundred ninety nine trillion nine hundred ninety nine billion nine hundred ninety nine million nine hundred ninety nine thousand nine hundred ninety nine)
        
        >>> ComposeNumber(100)
        'one hundred'
    
    Syllables(word: str)
        Count syllables in word/phrase
    
    WarnOnce()
    
    a_an(nextword)
        use a or an as an article for nextword
    
    cap(string)
        capitalize first letter
    
    punctuate(n, witha='.')
        adds a punctuation, strips of old punctuation
    
    scour(self, of='')
    
    translate(self, translator)
        Translate all items in treanslator
    
    unformat(text: str, /, query=1)
        Remove all capitals from text, strip it of extra spaces, translate
        written-out greek-letters or numbers. Et cetera
    
    write(text)
        Adds comas to numbers.

DATA

    endingpuncuation = '.?!'
    greek_letters = {'Alpha': 'Α', 'Beta': 'Β', 'Chi': 'Χ', 'Delta': 'Δ', ...
    inwordpunctuation = '-_'
    phrasepuncuation = ',–—()"\';:'
    subscript = {48: 8320, 49: 8321, 50: 8322, 51: 8323, 52: 8324, 53: 832...
    vowels = 'aeiou'