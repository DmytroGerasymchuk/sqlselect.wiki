# About

This project was created by the idea to write a lite-weight, platform-independet parser for SQL queries operating on DBMS-independet data placed in text files. Such files may be found all over the IT landscape, especially under UNIX, but also as data interchange Containers under Windows etc. Where such files contain large amount of information and especially must be processed together like relational tables, because foreign key relationshipts are present, a general SQL-capable tool instead of conventional AWK/grep/sed combination may be very useful and much more straightforward.

# A Way from Physical Bytes to High-Level Data

A first, robust but relatively simple in ist capabilities, version of **sqlselect** was written by me for years in pure standard-C. It was not easily extensible and complex to maintain. With C++ and OOD it should be easier to write a new, general-purpose software with much reachier capabilities.

To design it properly and incapsulate the functionality inside small and simple containers, not the monilitic parser was designed, but multiple layers designed as libraries:

* libtoken
  * **line_buffer** reads a physical character stream char-by-char, in a buffered way, provides a level of abstraction and higher-level access functions for reading chars, unreading chars, skipping an number of characters and skipping to the end of current physical line