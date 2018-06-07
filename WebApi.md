
A rudimentary web API is provided. The general idea is to allow control of the compile and play processes from 
your editor. Plugin for Sublime3 to be developed also.

# Commands

## POST localhost/nebulator/command/open/path/to/file
Open a file.  

Returns
```json
{
  "Request": "open/C:/Dev/Nebulator/Dev/dev.neb",
  "Result": "OK | ErrorMsg"
}
```

## POST localhost/nebulator/command/compile
Remote press of the compile button.  

Returns
```json
{
  "Request": "compile",
  "Result": [
    {
      "ErrorType": "Error",
      "SourceFile": "C:\\Dev\\Nebulator\\Dev\\dev.neb",
      "LineNumber": 35,
      "Message": "OK | ErrorMsg"
    }
  ]
}
```

## POST localhost/nebulator/command/start
Remote press of the start button.  

Returns
```json
{
    "Request": "start",
    "Result": "OK | Fail"
}
```

## POST localhost/nebulator/command/stop
Remote press of the stop button.  

Returns
```json
{
    "Request": "start",
    "Result": "OK | Fail"
}
```

## POST localhost/nebulator/command/rewind
Remote press of the rewind button.  

Returns
```json
{
    "Request": "start",
    "Result": "OK | Fail"
}
```
