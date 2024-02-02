# File Sharing Communication Protocol

The purpose of this protocol is to share files between the client and server.
Transport layer protocol: TCP.

Upon client startup, user is prompted to enter their username. Afterwards the entered username is sent to the server.
The server creates a dedicated storage folder for each unique user. The main thread of the server will Listen for new incoming client connections,
while the user will have a thread created for them, where the main communication between the client and server is looped.


## Client commands:

### Command set:
* GET
* PUT
* DELETE
* INFO
* LIST

Every command consists of 2 parts: the command type and the filepath.
After the user enters the command and filepath, when the user input is being processed, 
the filepath is added to the already existing relative path for the dedicated server/client storage folder. The server houses a separate storage
folder for each unique user.


### Command and filepath input examples:
* INFO sequenceDiagram.png
* LIST root
* LIST folder/hylian_shield.blend
* DELETE image.jpg
* PUT Sun-tzu-art-of-war.pdf
* GET images/memes/venezuelaneconomy.jpg


The communication between the client and server is looped, so communication could go on for as long as it is needed.

### *  GET command:
1. Along with the command, the user enters a filepath. 
2. The filepath specifies where exactly the file is located within the storage folder. 
3. Then the command and filepath are sent to the server. 
4. Afterwards the client side determines that the type of command entered is GET, it calls the corresponding "getFile" method of the server class.
5. getFile method first calls "readFile" method of the FileManager class.
6. readFile reads the file as binary, determines the size of the buffer and saves the contents to the buffer. Then it returns the buffer.
7. getFile retrieves the buffer size and sends it to the client.
8. The client accepts buffer size and prepares its buffer for the file.
9. The server sends the buffer with the file contents to the client.
10. The client accepts the buffer and with the "writeFile" method of the FileManager class saves the file at the specified filepath.


### * PUT command:
1. User enters command and filepath.
2. Client sends user input to the server.
3. Server processes the input, calls the corresponding "putFile" method of the server class. The server prepares to receive file buffer size.
4. Client finds file via specified path, reads it as binary, determines the size of the buffer and loads the file into the buffer.
5. Client sends the buffer size and the buffer itself.
6. The server accepts the buffer size, allocates a buffer for the file data.
7. The server calls the "writeFile" method of the FileManager class and saves the file in the specified filepath.

### * DELETE command:
1. User enters command and filepath.
2. Client sends user input to the server.
3. Server processes the input, calls the corresponding "deleteFile" method of the server class.
4. deleteFile finds the file at the specified filepath and deletes it.
5. After file deletion, the server sends confirmation to the client assuring that deletion was successful.

### * INFO command:
1. User enters command and filepath.
2. Client sends user input to the server.
3. Server processes the input, calls the corresponding "viewFileInfo" method of the server class.
4. viewFileInfo locates the specified file, extracts the desired information and concatenates it into a string.
5. Then the string containing file info is sent to the client, where it gets printed into console afterwards.

### * LIST command:
1. User enters command and filepath. The char '-' is a valid filepath input, it is used to list the files in the root of the file storage.
2. Client sends user input to the server.
3. Server processes the input, calls the corresponding "viewListInfo" method of the server class.
4. viewListInfo iterates over all the files in the specified directory while adding them to stringstream.
5. After all the file names have been added to the stringstream, they're converted to a c-string and sent to the client, where it get printed in console.