# About

This project was created by the idea to write a lite-weight, platform-independet parser for SQL queries operating on DBMS-independet data placed in text files. Such files may be found all over the IT landscape, especially under UNIX, but also as data interchange Containers under Windows etc. Where such files contain large amount of information and especially must be processed together like relational tables, because foreign key relationshipts are present, a general SQL-capable tool instead of conventional AWK/grep/sed combination may be very useful and much more straightforward.

# A Way from Physical Bytes to High-Level Data

A first, robust but relatively simple in ist capabilities, version of **sqlselect** was written by me for years in pure standard-C. It was not easily extensible and complex to maintain. With C++ and OOD it should be easier to write a new, general-purpose software with much reachier capabilities.

To design it properly and incapsulate the functionality inside small and simple containers, not the monilitic parser was designed, but multiple layers designed as libraries:

## libtoken

This library adds an abstraction layer, which **converts discrete physical chars** from the input streams **into** the output stream of **clearly identified tokens** applying specified rules like separators, special tokens like ( ) + - / *, qualifying specifiers like "..." or '...', and single-line comments beginning with user-defined sequences like //, --, etc.

* **line_buffer** reads a physical character stream char-by-char, in a buffered way, provides a level of abstraction and higher-level access functions for reading chars, unreading chars, skipping a number of characters and skipping to the end of current physical line
* **token** is a clearly identified logical, high-level element of input stream; it may be of one part or contain many **token_part**s (like RBDMS-like identifiers SERVER.SCHEMA.TABLE etc.)
* **token_stream** is configured with correct separators, text/token part qualifiers, etc. through **token_stream_settings** and uses **line_buffer** to read input characters and return **token**s through >> operator and may "unread" tokens back into internal buffer using << operator

## libtabular

This library interprets a stream of tokens as a table with header and the same number of columns in each row.

* **tabular_stream** is configured with correct separators, text/token part qualifiers, etc. through **tabular_stream_settings** and uses **token_stream**s to read first the header line and then line-for-line the body of the table; each line is represented as std::vector<**token**>

# Test Cases

A small program was implemented to check the Basic functionality of each library:

* **test_libtoken**
  * Dumps "semi-raw" chars read by **line_buffer** from an input file with an SQL statement
  * Dumps tokens read by **token_stream** from a text file containing a real-world sample SQL Statement
* **test_libtabular**
  * Dumps header and rows read by **tabular_stream**
    * from a CSV file with a header row located in the same file
    * from a whitespace-separated file where header row is located in the separate file