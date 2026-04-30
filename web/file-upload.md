# PHP

Nullbyte:

- Nullbytes cannot be inserted into file names. 
- Nevertheless theres a workaround regarding zip archives. The file type 
is an exception which allows to insert working nullbytes into the file name. 
- This must be implemented with a script and cannot be added by the file explorer or cmd

```
shell.php\x00.pdf
```

