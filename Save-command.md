### Quick introduction
The top level `Save` instruction generates parses the webpage's source code using XPath, structures it and stores it in the `storage` property of the `Parser` instance. Only XPath 1.0 is supported in this command, with the exception of an . [EXSLT extension for regular expressions](http://exslt.org/regexp/index.html).

The content described by the `Save` instruction determines the type of the output:
- **A single XPath:** <br>
   A single XPath returns a list containing every match of the given XPath, or collapses to a scalar if only a single match was found.
   ```yaml
   Save: //table//td[contains(., "example")]
   ```
- **A list of XPath:** <br>
   A single XPath returns a list containing every match of the given XPath, or collapses to a scalar if only a single match was found.
   ```yaml
   Save:
     - //table//td[contains(., "title")]
     - //table//td[contains(., "title")]
   ```
 

### Vali