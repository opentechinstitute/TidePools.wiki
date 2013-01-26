## 1/22/13

**Work in progress includes research and selection of suitable markup and coding standards, and modification of existing syntax to bring it into compliance.  This will give us a clean body of code to work with, making it easier to understand, add new features, and debug.  Standards must be chosen for the following content:**

---
### HTML/XHTML
The [W3C](http://w3c.org) is the final authority on HTML/XHTML.  We need to choose a document type, and then model the existing markup after that standard.  

Online validator/tidy utilities:
- [W3C: Markup Validation Service](http://validator.w3.org/)
- [Infohound: HTML Tidy](http://infohound.net/tidy/)  

Local tidy utility:
- [Sourceforge: Tidy](http://tidy.sourceforge.net/)  


### PHP
The [Zend Framework coding standard for PHP](http://framework.zend.com/manual/1.12/en/coding-standard.html) appears to be the most recommended standard to follow.  Existing PHP files are currently being modified to bring them more in line with this standard.  

Online validators:
- [MeanDeviation: PHP Syntax Check](http://www.meandeviation.com/tutorials/learnphp/php-syntax-check/v4/syntax-check.php)
- [icosaedro.it: PHPLint Online](http://www.icosaedro.it/phplint/phplint-on-line.html)
- [PHP Code Checker](http://phpcodechecker.com/)  


### JavaScript
So far, there seem to be a number of standards.  We are currently reviewing options, especially [Douglas Crockford's "Code Conventions for the JavaScript Language"](http://javascript.crockford.com/code.html).  We seek to utilize one that will be similar in style to the one we use for PHP.  

Online validator:
- [JSLint](http://www.jslint.com/)

Local validator:
- [GitHub: JSLint by Douglas Crockford](https://github.com/douglascrockford/JSLint)
