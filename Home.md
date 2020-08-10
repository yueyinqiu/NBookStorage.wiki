Welcome to the NBookStorage wiki!

***
This plugin can save your books.  
Then you can get them as a writeable ones or written ones.  
You can also set the title, author, generation of the books.

***
Use Cases:

**To toggle a written book as a writeable one then sign it as the original:**
- Hold the book in your hand;
- Issue '/nbooks override temp';
- Issue '/nbooks get temp WRITEABLE_BOOK'; (In some versions, it should be 'BOOK_AND_QUILL')
- Edit its content;
- Issue '/nbooks override temp';
- Issue '/nbooks get temp WRITTEN_BOOK'.

**To change a book's author:**
- Hold the book in your hand;
- Issue '/nbooks override temp';
- Issue '/nbooks meta author temp Notch';
- Issue '/nbooks get temp WRITTEN_BOOK'.