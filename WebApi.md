
TODOX Coming soon...  

A rudimentary web API is provided. The general idea is to allow control of the compile and play processes from 
your editor. Plugin for Sublime3 to be developed also.

See Server\TestClient.cs.

# Commands
POST localhost/nebulator/command/{which}
- which is one of "start", "stop", "rewind", "compile".
- returns:
