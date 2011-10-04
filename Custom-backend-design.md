Check out http://www.github.com/hbons/Rainbows for the current state.

Required features:

- Upload
  * Chunk up files, encrypt them (optional), and add to a database.
  * Sync database with server.
- Download
  * Server keeps a history of all the chunks, even when they're out of the current tree.
  * Clients only keeps chunks locally that are in the current tree.
- History
  * Deleting a file deletes all the chunks from the Client database, but not the Server.
  * Both Server and Clients keep a history of the tree.
- Conflicts